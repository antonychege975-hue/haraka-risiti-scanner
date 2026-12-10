# haraka-risiti-scanner
npm create vite@latest duka-pos -- --template react-ts
cd duka-pos
npm install lucide-react tesseract.js idb-keyval jspdf
npm install -D tailwindcss postcss autoprefixer vite-plugin-pwa
npx tailwindcss init -p
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
};
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    react(),
    VitePWA({
      registerType: 'autoUpdate',
      includeAssets: ['favicon.ico', 'apple-touch-icon.png'],
      manifest: {
        name: 'Duka Risiti & Stock',
        short_name: 'DukaPos',
        description: 'Offline Receipt, Invoice, Catalog & Credit Tracker',
        theme_color: '#059669',
        background_color: '#f8fafc',
        display: 'standalone',
        icons: [
          {
            src: '/icon-192.png',
            sizes: '192x192',
            type: 'image/png',
          },
          {
            src: '/icon-512.png',
            sizes: '512x512',
            type: 'image/png',
          },
        ],
      },
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,wasm}'],
      },
    }),
  ],
});
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  @apply bg-slate-50 text-slate-900 antialiased select-none;
}
export type DocType = 'RCT' | 'INV' | 'QT';
export type PaymentStatus = 'Paid' | 'Unpaid' | 'Partial';

export interface LineItem {
  id: string;
  description: string;
  qty: number;
  unitPrice: number;
}

export interface BusinessProfile {
  name: string;
  phone: string;
  location: string;
  kraPin: string;
  logoDataUrl?: string;
}

export interface DocumentRecord {
  id: string;
  type: DocType;
  number: string;
  date: string;
  clientName: string;
  status: PaymentStatus;
  items: LineItem[];
  applyVat: boolean;
  totalKsh: number;
}

export interface ShopGood {
  id: string;
  name: string;
  unit: string;
  price: number;
  stock?: number;
  rawNote: string;
  photoDataUrl?: string;
  updatedAt: string;
}

export interface TransactionRecord {
  id: string;
  kind: 'SOLD' | 'LEND';
  itemName: string;
  qty: number;
  amountKsh: number;
  customerName?: string;
  phoneOrNote?: string;
  timestamp: string;
  settled: boolean;
}
export interface ParsedNote {
  name: string;
  unit: string;
  price: number;
}

export function parseShopNote(raw: string): ParsedNote {
  const cleaned = raw.trim();
  // Extract trailing or "cost X" price
  const priceMatch = cleaned.match(/(?:cost|price|ksh|@)?\s*(\d+(?:\.\d+)?)\s*$/i);
  const price = priceMatch ? parseFloat(priceMatch[1]) : 0;

  const withoutPrice = priceMatch
    ? cleaned.slice(0, priceMatch.index).trim()
    : cleaned;

  // Match common Kenyan retail units/portions (1/2, ½, 1/4, ¼, kg, g, pkt, pc, ltr)
  const unitMatch = withoutPrice.match(
    /\b(1\/2|½|1\/4|¼|3\/4|¾|\d+(?:\.\d+)?\s*(?:kg|g|ml|l|ltr|pkt|pc|pcs))\b/i
  );

  const unit = unitMatch ? unitMatch[1] : '1 pc';
  const name = unitMatch
    ? withoutPrice.replace(unitMatch[0], '').replace(/\s+/g, ' ').trim()
    : withoutPrice || 'Unnamed Item';

  return {
    name: name.charAt(0).toUpperCase() + name.slice(1),
    unit,
    price,
  };
}
import { get, set } from 'idb-keyval';
import {
  BusinessProfile,
  DocumentRecord,
  ShopGood,
  TransactionRecord,
} from '../types';

const KEYS = {
  PROFILE: 'duka_profile_v1',
  GOODS: 'duka_goods_v1',
  DOCS: 'duka_docs_v1',
  TXNS: 'duka_txns_v1',
};

const DEFAULT_PROFILE: BusinessProfile = {
  name: 'Baraka General Shop',
  phone: '0712 345 678',
  location: 'Nakuru, Kenya',
  kraPin: 'A001234567Z',
};

export async function loadProfile(): Promise<BusinessProfile> {
  return (await get<BusinessProfile>(KEYS.PROFILE)) || DEFAULT_PROFILE;
}

export async function saveProfile(profile: BusinessProfile): Promise<void> {
  await set(KEYS.PROFILE, profile);
}

export async function loadGoods(): Promise<ShopGood[]> {
  return (await get<ShopGood[]>(KEYS.GOODS)) || [];
}

export async function saveGoods(goods: ShopGood[]): Promise<void> {
  await set(KEYS.GOODS, goods);
}

export async function loadDocs(): Promise<DocumentRecord[]> {
  return (await get<DocumentRecord[]>(KEYS.DOCS)) || [];
}

export async function saveDocs(docs: DocumentRecord[]): Promise<void> {
  await set(KEYS.DOCS, docs);
}

export async function loadTxns(): Promise<TransactionRecord[]> {
  return (await get<TransactionRecord[]>(KEYS.TXNS)) || [];
}

export async function saveTxns(txns: TransactionRecord[]): Promise<void> {
  await set(KEYS.TXNS, txns);
}

export function fileToDataUrl(file: File): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(String(reader.result));
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}
import { jsPDF } from 'jspdf';
import { BusinessProfile, DocumentRecord } from '../types';

export function downloadDocumentPdf(doc: DocumentRecord, profile: BusinessProfile) {
  const pdf = new jsPDF({ unit: 'mm', format: 'a5' });
  let y = 14;

  pdf.setFontSize(14);
  pdf.setFont('helvetica', 'bold');
  pdf.text(profile.name, 12, y);
  y += 6;

  pdf.setFontSize(9);
  pdf.setFont('helvetica', 'normal');
  pdf.text(`${profile.location} | Tel: ${profile.phone}`, 12, y);
  y += 5;
  if (profile.kraPin) {
    pdf.text(`KRA PIN: ${profile.kraPin}`, 12, y);
    y += 6;
  }

  pdf.line(12, y, 136, y);
  y += 6;

  const titleMap = { RCT: 'RECEIPT', INV: 'INVOICE', QT: 'QUOTATION' };
  pdf.setFontSize(11);
  pdf.setFont('helvetica', 'bold');
  pdf.text(`${titleMap[doc.type]} #${doc.number}`, 12, y);
  pdf.text(`Status: ${doc.status.toUpperCase()}`, 95, y);
  y += 5;

  pdf.setFontSize(9);
  pdf.setFont('helvetica', 'normal');
  pdf.text(`Date: ${doc.date}`, 12, y);
  pdf.text(`Client: ${doc.clientName || 'Walk-in Customer'}`, 70, y);
  y += 7;

  pdf.setFont('helvetica', 'bold');
  pdf.text('Item', 12, y);
  pdf.text('Qty', 82, y);
  pdf.text('Price', 98, y);
  pdf.text('Total', 118, y);
  y += 3;
  pdf.line(12, y, 136, y);
  y += 5;

  pdf.setFont('helvetica', 'normal');
  doc.items.forEach((item) => {
    const lineTotal = item.qty * item.unitPrice;
    pdf.text(item.description.slice(0, 32), 12, y);
    pdf.text(String(item.qty), 82, y);
    pdf.text(item.unitPrice.toFixed(0), 98, y);
    pdf.text(lineTotal.toFixed(0), 118, y);
    y += 5;
  });

  y += 3;
  pdf.line(12, y, 136, y);
  y += 6;

  const subtotal = doc.items.reduce((sum, i) => sum + i.qty * i.unitPrice, 0);
  if (doc.applyVat) {
    pdf.text(`Subtotal: Ksh ${subtotal.toFixed(2)}`, 85, y);
    y += 5;
    pdf.text(`VAT (16%): Ksh ${(subtotal * 0.16).toFixed(2)}`, 85, y);
    y += 5;
  }

  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(11);
  pdf.text(`TOTAL: Ksh ${doc.totalKsh.toFixed(2)}`, 85, y);

  pdf.save(`${doc.number}.pdf`);
}

export function buildWhatsAppUrl(doc: DocumentRecord, profile: BusinessProfile): string {
  const titleMap = { RCT: 'Receipt', INV: 'Invoice', QT: 'Quote' };
  const lines = [
    `*${profile.name}*`,
    `${titleMap[doc.type]}: *${doc.number}* (${doc.date})`,
    `Client: ${doc.clientName || 'Walk-in Customer'}`,
    `Status: ${doc.status}`,
    '---',
    ...doc.items.map(
      (i) => `• ${i.description} (${i.qty} x ${i.unitPrice}) = Ksh ${i.qty * i.unitPrice}`
    ),
    '---',
    `*Total: Ksh ${doc.totalKsh.toFixed(2)}*`,
  ];
  return `https://wa.me/?text=${encodeURIComponent(lines.join('\n'))}`;
}
import React, { useState } from 'react';
import {
  FileText,
  Plus,
  Trash2,
  Download,
  Share2,
  CheckCircle2,
  Building2,
} from 'lucide-react';
import {
  BusinessProfile,
  DocType,
  DocumentRecord,
  LineItem,
  PaymentStatus,
} from '../types';
import { fileToDataUrl } from '../utils/storage';
import { buildWhatsAppUrl, downloadDocumentPdf } from '../utils/pdfExport';

interface Props {
  profile: BusinessProfile;
  onSaveProfile: (p: BusinessProfile) => void;
  docs: DocumentRecord[];
  onSaveDoc: (doc: DocumentRecord) => void;
  prefilledItems: LineItem[];
  onClearPrefilled: () => void;
}

export const DocumentBuilder: React.FC<Props> = ({
  profile,
  onSaveProfile,
  docs,
  onSaveDoc,
  prefilledItems,
  onClearPrefilled,
}) => {
  const [docType, setDocType] = useState<DocType>('RCT');
  const [clientName, setClientName] = useState('');
  const [status, setStatus] = useState<PaymentStatus>('Paid');
  const [applyVat, setApplyVat] = useState(false);
  const [showProfileEdit, setShowProfileEdit] = useState(false);
  const [items, setItems] = useState<LineItem[]>(
    prefilledItems.length > 0
      ? prefilledItems
      : [{ id: crypto.randomUUID(), description: '', qty: 1, unitPrice: 0 }]
  );

  React.useEffect(() => {
    if (prefilledItems.length > 0) {
      setItems(prefilledItems);
      onClearPrefilled();
    }
  }, [prefilledItems, onClearPrefilled]);

  const countForType = docs.filter((d) => d.type === docType).length + 1;
  const docNumber = `${docType}-${String(countForType).padStart(3, '0')}`;
  const today = new Date().toISOString().slice(0, 10);

  const subtotal = items.reduce((sum, i) => sum + i.qty * i.unitPrice, 0);
  const vatAmount = applyVat ? subtotal * 0.16 : 0;
  const totalKsh = subtotal + vatAmount;

  const currentDoc: DocumentRecord = {
    id: crypto.randomUUID(),
    type: docType,
    number: docNumber,
    date: today,
    clientName,
    status,
    items: items.filter((i) => i.description.trim() !== ''),
    applyVat,
    totalKsh,
  };

  const updateItem = (id: string, field: keyof LineItem, value: string | number) => {
    setItems((prev) =>
      prev.map((item) => (item.id === id ? { ...item, [field]: value } : item))
    );
  };

  const handleLogoUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const dataUrl = await fileToDataUrl(file);
    onSaveProfile({ ...profile, logoDataUrl: dataUrl });
  };

  const handleExportPdf = () => {
    onSaveDoc(currentDoc);
    downloadDocumentPdf(currentDoc, profile);
  };

  return (
    <div className="space-y-4 pb-24">
      {/* Document Type Switcher */}
      <div className="grid grid-cols-3 gap-2 bg-slate-200 p-1 rounded-xl">
        {(['RCT', 'INV', 'QT'] as DocType[]).map((t) => (
          <button
            key={t}
            onClick={() => setDocType(t)}
            className={`py-2.5 rounded-lg font-semibold text-sm transition ${
              docType === t
                ? 'bg-emerald-600 text-white shadow'
                : 'text-slate-700 hover:bg-slate-300/60'
            }`}
          >
            {t === 'RCT' ? 'Receipt' : t === 'INV' ? 'Invoice' : 'Quote'}
          </button>
        ))}
      </div>

      {/* Business Profile Toggle */}
      <div className="bg-white rounded-xl p-4 shadow-sm border border-slate-200">
        <div className="flex items-center justify-between">
          <div className="flex items-center gap-3">
            {profile.logoDataUrl ? (
              <img
                src={profile.logoDataUrl}
                alt="Logo"
                className="w-10 h-10 rounded-lg object-cover border"
              />
            ) : (
              <div className="w-10 h-10 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center">
                <Building2 className="w-5 h-5" />
              </div>
            )}
            <div>
              <p className="font-bold text-slate-800">{profile.name}</p>
              <p className="text-xs text-slate-500">
                {profile.location} • {profile.phone}
              </p>
            </div>
          </div>
          <button
            onClick={() => setShowProfileEdit(!showProfileEdit)}
            className="text-xs font-semibold text-emerald-700 px-3 py-1.5 rounded-lg bg-emerald-50"
          >
            {showProfileEdit ? 'Done' : 'Edit Info'}
          </button>
        </div>

        {showProfileEdit && (
          <div className="mt-4 pt-4 border-t border-slate-100 grid grid-cols-1 gap-2.5 text-sm">
            <input
              className="border rounded-lg p-2.5"
              placeholder="Business Name"
              value={profile.name}
              onChange={(e) => onSaveProfile({ ...profile, name: e.target.value })}
            />
            <div className="grid grid-cols-2 gap-2">
              <input
                className="border rounded-lg p-2.5"
                placeholder="Phone"
                value={profile.phone}
                onChange={(e) => onSaveProfile({ ...profile, phone: e.target.value })}
              />
              <input
                className="border rounded-lg p-2.5"
                placeholder="Location"
                value={profile.location}
                onChange={(e) =>
                  onSaveProfile({ ...profile, location: e.target.value })
                }
              />
            </div>
            <div className="grid grid-cols-2 gap-2 items-center">
              <input
                className="border rounded-lg p-2.5"
                placeholder="KRA PIN"
                value={profile.kraPin}
                onChange={(e) => onSaveProfile({ ...profile, kraPin: e.target.value })}
              />
              <label className="text-xs bg-slate-100 p-2.5 rounded-lg text-center font-medium cursor-pointer">
                Upload Logo
                <input
                  type="file"
                  accept="image/*"
                  className="hidden"
                  onChange={handleLogoUpload}
                />
              </label>
            </div>
          </div>
        )}
      </div>

      {/* Document Meta & Payment Status */}
      <div className="bg-white rounded-xl p-4 shadow-sm border border-slate-200 space-y-3">
        <div className="flex justify-between items-center">
          <span className="text-xs font-bold uppercase tracking-wider text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-md">
            {docNumber}
          </span>
          <span className="text-xs text-slate-500">{today}</span>
        </div>

        <input
          type="text"
          placeholder="Client / Customer Name"
          value={clientName}
          onChange={(e) => setClientName(e.target.value)}
          className="w-full border border-slate-300 rounded-lg p-3 text-sm focus:outline-emerald-600"
        />

        <div className="flex items-center justify-between gap-2">
          <div className="flex gap-1.5">
            {(['Paid', 'Unpaid', 'Partial'] as PaymentStatus[]).map((st) => (
              <button
                key={st}
                onClick={() => setStatus(st)}
                className={`px-3 py-1.5 rounded-lg text-xs font-semibold border ${
                  status === st
                    ? 'bg-slate-800 text-white border-slate-800'
                    : 'bg-white text-slate-600 border-slate-300'
                }`}
              >
                {st}
              </button>
            ))}
          </div>
          {status !== 'Paid' && (
            <button
              onClick={() => setStatus('Paid')}
              className="flex items-center gap-1 text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1.5 rounded-lg"
            >
              <CheckCircle2 className="w-3.5 h-3.5" /> Mark as paid
            </button>
          )}
        </div>
      </div>

      {/* Line Items */}
      <div className="bg-white rounded-xl p-4 shadow-sm border border-slate-200 space-y-3">
        <h3 className="font-bold text-sm text-slate-700 flex items-center gap-1.5">
          <FileText className="w-4 h-4 text-emerald-600" /> Line Items
        </h3>

        {items.map((item) => (
          <div
            key={item.id}
            className="grid grid-cols-12 gap-2 items-center bg-slate-50 p-2 rounded-lg"
          >
            <input
              className="col-span-5 border bg-white rounded-md p-2 text-sm"
              placeholder="Item"
              value={item.description}
              onChange={(e) => updateItem(item.id, 'description', e.target.value)}
            />
            <input
              type="number"
              className="col-span-2 border bg-white rounded-md p-2 text-sm text-center"
              placeholder="Qty"
              value={item.qty}
              onChange={(e) =>
                updateItem(item.id, 'qty', Math.max(0, Number(e.target.value)))
              }
            />
            <input
              type="number"
              className="col-span-3 border bg-white rounded-md p-2 text-sm text-right"
              placeholder="Price"
              value={item.unitPrice || ''}
              onChange={(e) =>
                updateItem(item.id, 'unitPrice', Math.max(0, Number(e.target.value)))
              }
            />
            <button
              onClick={() => setItems((prev) => prev.filter((i) => i.id !== item.id))}
              className="col-span-2 flex justify-center text-rose-500 p-2"
            >
              <Trash2 className="w-4 h-4" />
            </button>
          </div>
        ))}

        <button
          onClick={() =>
            setItems((prev) => [
              ...prev,
              { id: crypto.randomUUID(), description: '', qty: 1, unitPrice: 0 },
            ])
          }
          className="w-full py-2.5 border-2 border-dashed border-slate-300 rounded-xl text-sm font-semibold text-slate-600 flex items-center justify-center gap-1.5 hover:border-emerald-500 hover:text-emerald-700"
        >
          <Plus className="w-4 h-4" /> Add Line Item
        </button>

        {/* VAT & Totals */}
        <div className="pt-3 border-t border-slate-100 space-y-2">
          <label className="flex items-center justify-between text-sm text-slate-600">
            <span>Include VAT (16%)</span>
            <input
              type="checkbox"
              checked={applyVat}
              onChange={(e) => setApplyVat(e.target.checked)}
              className="w-4 h-4 accent-emerald-600"
            />
          </label>
          <div className="flex justify-between items-center text-lg font-extrabold text-slate-900">
            <span>Total</span>
            <span className="text-emerald-700">Ksh {totalKsh.toFixed(2)}</span>
          </div>
        </div>
      </div>

      {/* Live Preview Card */}
      <div className="bg-slate-800 text-slate-100 rounded-xl p-4 text-xs space-y-2">
        <div className="flex justify-between text-slate-400">
          <span>LIVE PREVIEW • {docNumber}</span>
          <span>{status.toUpperCase()}</span>
        </div>
        <p className="font-bold text-sm text-white">{profile.name}</p>
        <p className="text-slate-300">Client: {clientName || 'Walk-in Customer'}</p>
        <div className="border-t border-slate-700 pt-2 space-y-1">
          {items
            .filter((i) => i.description)
            .map((i) => (
              <div key={i.id} className="flex justify-between">
                <span>
                  {i.description} × {i.qty}
                </span>
                <span>Ksh {(i.qty * i.unitPrice).toFixed(0)}</span>
              </div>
            ))}
        </div>
        <div className="border-t border-slate-700 pt-2 flex justify-between font-bold text-sm text-emerald-400">
          <span>TOTAL</span>
          <span>Ksh {totalKsh.toFixed(2)}</span>
        </div>
      </div>

      {/* Export Actions */}
      <div className="grid grid-cols-2 gap-3">
        <button
          onClick={handleExportPdf}
          className="bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3.5 rounded-xl flex items-center justify-center gap-2 shadow-sm"
        >
          <Download className="w-5 h-5" /> Save & PDF
        </button>
        <a
          href={buildWhatsAppUrl(currentDoc, profile)}
          target="_blank"
          rel="noreferrer"
          onClick={() => onSaveDoc(currentDoc)}
          className="bg-slate-800 hover:bg-slate-900 text-white font-bold py-3.5 rounded-xl flex items-center justify-center gap-2 shadow-sm"
        >
          <Share2 className="w-5 h-5" /> WhatsApp
        </a>
      </div>
    </div>
  );
};
import React, { useState } from 'react';
import { Camera, Plus, Edit3, ShoppingBag, HandCoins, FilePlus } from 'lucide-react';
import { ShopGood } from '../types';
import { parseShopNote } from '../utils/parser';
import { fileToDataUrl } from '../utils/storage';

interface Props {
  goods: ShopGood[];
  onSaveGoods: (updated: ShopGood[]) => void;
  onQuickAction: (item: ShopGood, action: 'SOLD' | 'LEND' | 'DOC') => void;
}

export const ShopCatalog: React.FC<Props> = ({
  goods,
  onSaveGoods,
  onQuickAction,
}) => {
  const [rawNote, setRawNote] = useState('');
  const [stock, setStock] = useState('');
  const [photoDataUrl, setPhotoDataUrl] = useState<string | undefined>();
  const [editingId, setEditingId] = useState<string | null>(null);

  const preview = parseShopNote(rawNote);

  const handlePhoto = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const url = await fileToDataUrl(file);
    setPhotoDataUrl(url);
  };

  const handleSaveItem = (e: React.FormEvent) => {
    e.preventDefault();
    if (!rawNote.trim()) return;
    const parsed = parseShopNote(rawNote);

    if (editingId) {
      onSaveGoods(
        goods.map((g) =>
          g.id === editingId
            ? {
                ...g,
                name: parsed.name,
                unit: parsed.unit,
                price: parsed.price,
                stock: stock ? Number(stock) : undefined,
                rawNote,
                photoDataUrl: photoDataUrl ?? g.photoDataUrl,
                updatedAt: new Date().toISOString(),
              }
            : g
        )
      );
      setEditingId(null);
    } else {
      const newItem: ShopGood = {
        id: crypto.randomUUID(),
        name: parsed.name,
        unit: parsed.unit,
        price: parsed.price,
        stock: stock ? Number(stock) : undefined,
        rawNote,
        photoDataUrl,
        updatedAt: new Date().toISOString(),
      };
      onSaveGoods([newItem, ...goods]);
    }

    setRawNote('');
    setStock('');
    setPhotoDataUrl(undefined);
  };

  const startEdit = (item: ShopGood) => {
    setEditingId(item.id);
    setRawNote(item.rawNote);
    setStock(item.stock !== undefined ? String(item.stock) : '');
    setPhotoDataUrl(item.photoDataUrl);
  };

  return (
    <div className="space-y-4 pb-24">
      <form
        onSubmit={handleSaveItem}
        className="bg-white rounded-xl p-4 shadow-sm border border-slate-200 space-y-3"
      >
        <h2 className="font-bold text-slate-800">
          {editingId ? 'Edit Shop Item' : 'Add Shop Good (Offline)'}
        </h2>

        <input
          type="text"
          placeholder='e.g. "sukari ½ cost 70" or "unga 2kg 180"'
          value={rawNote}
          onChange={(e) => setRawNote(e.target.value)}
          className="w-full border border-slate-300 rounded-xl p-3 text-sm focus:outline-emerald-600"
        />

        {rawNote.trim() && (
          <div className="text-xs bg-emerald-50 text-emerald-800 px-3 py-2 rounded-lg flex justify-between">
            <span>
              Parsed: <strong>{preview.name}</strong> ({preview.unit})
            </span>
            <span className="font-bold">Ksh {preview.price}</span>
          </div>
        )}

        <div className="grid grid-cols-2 gap-2">
          <input
            type="number"
            placeholder="Stock count (optional)"
            value={stock}
            onChange={(e) => setStock(e.target.value)}
            className="border border-slate-300 rounded-xl p-2.5 text-sm"
          />

          <label className="flex items-center justify-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-xs rounded-xl p-2.5 cursor-pointer">
            <Camera className="w-4 h-4 text-emerald-600" />
            {photoDataUrl ? 'Photo Attached' : 'Photo / Camera'}
            <input
              type="file"
              accept="image/*"
              capture="environment"
              className="hidden"
              onChange={handlePhoto}
            />
          </label>
        </div>

        <button
          type="submit"
          className="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl flex items-center justify-center gap-2"
        >
          <Plus className="w-5 h-5" />
          {editingId ? 'Update Item' : 'Save to Catalog'}
        </button>
      </form>

      {/* Catalog Grid */}
      <div className="space-y-2.5">
        {goods.length === 0 && (
          <p className="text-center text-sm text-slate-400 py-8">
            No saved goods yet. Add items above for fast offline lookup.
          </p>
        )}

        {goods.map((item) => (
          <div
            key={item.id}
            className="bg-white rounded-xl p-3.5 shadow-sm border border-slate-200 space-y-3"
          >
            <div className="flex items-center gap-3">
              {item.photoDataUrl ? (
                <img
                  src={item.photoDataUrl}
                  alt={item.name}
                  className="w-14 h-14 rounded-lg object-cover border"
                />
              ) : (
                <div className="w-14 h-14 rounded-lg bg-slate-100 flex items-center justify-center text-slate-400 text-xs font-bold">
                  NO IMG
                </div>
              )}

              <div className="flex-1 min-w-0">
                <div className="flex items-center justify-between">
                  <h3 className="font-bold text-slate-800 truncate">{item.name}</h3>
                  <button
                    onClick={() => startEdit(item)}
                    className="text-slate-400 hover:text-slate-700 p-1"
                  >
                    <Edit3 className="w-4 h-4" />
                  </button>
                </div>
                <p className="text-xs text-slate-500">
                  Unit: {item.unit}{' '}
                  {item.stock !== undefined ? `• Stock: ${item.stock}` : ''}
                </p>
                <p className="text-sm font-extrabold text-emerald-700">
                  Ksh {item.price}
                </p>
              </div>
            </div>

            <div className="grid grid-cols-3 gap-2 pt-1">
              <button
                onClick={() => onQuickAction(item, 'SOLD')}
                className="bg-emerald-600 text-white text-xs font-bold py-2.5 rounded-lg flex items-center justify-center gap-1"
              >
                <ShoppingBag className="w-3.5 h-3.5" /> Sold
              </button>
              <button
                onClick={() => onQuickAction(item, 'LEND')}
                className="bg-amber-500 text-white text-xs font-bold py-2.5 rounded-lg flex items-center justify-center gap-1"
              >
                <HandCoins className="w-3.5 h-3.5" /> Lend
              </button>
              <button
                onClick={() => onQuickAction(item, 'DOC')}
                className="bg-slate-800 text-white text-xs font-bold py-2.5 rounded-lg flex items-center justify-center gap-1"
              >
                <FilePlus className="w-3.5 h-3.5" /> + Receipt
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};
import React, { useState } from 'react';
import Tesseract from 'tesseract.js';
import { ScanLine, Camera, ShoppingBag, HandCoins, FilePlus, PlusCircle } from 'lucide-react';
import { ShopGood } from '../types';
import { parseShopNote } from '../utils/parser';

interface Props {
  goods: ShopGood[];
  onSaveNewGood: (good: ShopGood) => void;
  onQuickAction: (item: ShopGood, action: 'SOLD' | 'LEND' | 'DOC') => void;
}

export const OfflineScanner: React.FC<Props> = ({
  goods,
  onSaveNewGood,
  onQuickAction,
}) => {
  const [scanning, setScanning] = useState(false);
  const [progress, setProgress] = useState(0);
  const [ocrText, setOcrText] = useState('');
  const [matchedGood, setMatchedGood] = useState<ShopGood | null>(null);

  const handleScanImage = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    setScanning(true);
    setProgress(0);
    setMatchedGood(null);

    try {
      const result = await Tesseract.recognize(file, 'eng', {
        logger: (m) => {
          if (m.status === 'recognizing text') {
            setProgress(Math.round(m.progress * 100));
          }
        },
      });

      const text = result.data.text.trim();
      setOcrText(text);

      const parsed = parseShopNote(text);
      const found = goods.find(
        (g) =>
          text.toLowerCase().includes(g.name.toLowerCase()) ||
          g.name.toLowerCase().includes(parsed.name.toLowerCase())
      );
      setMatchedGood(found || null);
    } finally {
      setScanning(false);
    }
  };

  const handleSaveParsedAsNew = () => {
    if (!ocrText) return;
    const parsed = parseShopNote(ocrText);
    const created: ShopGood = {
      id: crypto.randomUUID(),
      name: parsed.name,
      unit: parsed.unit,
      price: parsed.price,
      rawNote: ocrText,
      updatedAt: new Date().toISOString(),
    };
    onSaveNewGood(created);
    setMatchedGood(created);
  };

  return (
    <div className="space-y-4 pb-24">
      <div className="bg-white rounded-xl p-5 shadow-sm border border-slate-200 text-center space-y-4">
        <div className="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-700 mx-auto flex items-center justify-center">
          <ScanLine className="w-8 h-8" />
        </div>
        <div>
          <h2 className="font-bold text-slate-800 text-lg">Offline Label & Note Scanner</h2>
          <p className="text-xs text-slate-500 mt-1">
            Snap a price tag or note (e.g. &ldquo;sukari ½ cost 70&rdquo;) to match saved goods locally.
          </p>
        </div>

        <label className="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-4 rounded-xl flex items-center justify-center gap-2 cursor-pointer shadow">
          <Camera className="w-5 h-5" />
          {scanning ? `Scanning (${progress}%)...` : 'Scan Camera / Photo'}
          <input
            type="file"
            accept="image/*"
            capture="environment"
            disabled={scanning}
            className="hidden"
            onChange={handleScanImage}
          />
        </label>
      </div>

      {ocrText && (
        <div className="bg-white rounded-xl p-4 shadow-sm border border-slate-200 space-y-3">
          <p className="text-xs font-bold uppercase text-slate-400">Detected Text</p>
          <p className="text-sm font-mono bg-slate-100 p-2.5 rounded-lg text-slate-800">
            {ocrText}
          </p>

          {matchedGood ? (
            <div className="border-t pt-3 space-y-3">
              <div className="flex items-center justify-between">
                <div>
                  <span className="text-xs bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded font-semibold">
                    Catalog Match
                  </span>
                  <h3 className="font-bold text-base text-slate-900 mt-1">
                    {matchedGood.name} ({matchedGood.unit})
                  </h3>
                </div>
                <p className="text-lg font-extrabold text-emerald-700">
                  Ksh {matchedGood.price}
                </p>
              </div>

              <div className="grid grid-cols-3 gap-2">
                <button
                  onClick={() => onQuickAction(matchedGood, 'SOLD')}
                  className="bg-emerald-600 text-white text-xs font-bold py-3 rounded-lg flex items-center justify-center gap-1"
                >
                  <ShoppingBag className="w-4 h-4" /> Sold
                </button>
                <button
                  onClick={() => onQuickAction(matchedGood, 'LEND')}
                  className="bg-amber-500 text-white text-xs font-bold py-3 rounded-lg flex items-center justify-center gap-1"
                >
                  <HandCoins className="w-4 h-4" /> Lend
                </button>
                <button
                  onClick={() => onQuickAction(matchedGood, 'DOC')}
                  className="bg-slate-800 text-white text-xs font-bold py-3 rounded-lg flex items-center justify-center gap-1"
                >
                  <FilePlus className="w-4 h-4" /> + Receipt
                </button>
              </div>
            </div>
          ) : (
            <div className="border-t pt-3 flex items-center justify-between">
              <span className="text-xs text-slate-500">Not in Shop Goods yet</span>
              <button
                onClick={handleSaveParsedAsNew}
                className="bg-slate-800 text-white text-xs font-bold px-3.5 py-2 rounded-lg flex items-center gap-1.5"
              >
                <PlusCircle className="w-4 h-4" /> Save as New Item
              </button>
            </div>
          )}
        </div>
      )}
    </div>
  );
};
import React, { useState } from 'react';
import { Search, CheckCircle, ShoppingBag, HandCoins } from 'lucide-react';
import { TransactionRecord } from '../types';

interface Props {
  txns: TransactionRecord[];
  onSettleLend: (id: string) => void;
  onAddQuickTxn: (txn: TransactionRecord) => void;
}

export const SoldLendHistory: React.FC<Props> = ({
  txns,
  onSettleLend,
  onAddQuickTxn,
}) => {
  const [filter, setFilter] = useState<'ALL' | 'SOLD' | 'LEND'>('ALL');
  const [search, setSearch] = useState('');

  // Quick Entry State
  const [itemName, setItemName] = useState('');
  const [qty, setQty] = useState(1);
  const [amountKsh, setAmountKsh] = useState('');
  const [customerName, setCustomerName] = useState('');
  const [phoneOrNote, setPhoneOrNote] = useState('');
  const [dateTime, setDateTime] = useState(() =>
    new Date().toISOString().slice(0, 16)
  );

  const recordEntry = (kind: 'SOLD' | 'LEND') => {
    if (!itemName.trim() || !amountKsh) return;
    if (kind === 'LEND' && !customerName.trim()) {
      alert('Please enter borrower/customer name for Lend records.');
      return;
    }

    onAddQuickTxn({
      id: crypto.randomUUID(),
      kind,
      itemName: itemName.trim(),
      qty,
      amountKsh: Number(amountKsh),
      customerName: customerName.trim() || undefined,
      phoneOrNote: phoneOrNote.trim() || undefined,
      timestamp: new Date(dateTime).toISOString(),
      settled: kind === 'SOLD',
    });

    setItemName('');
    setQty(1);
    setAmountKsh('');
    setCustomerName('');
    setPhoneOrNote('');
  };

  const filtered = txns.filter((t) => {
    if (filter !== 'ALL' && t.kind !== filter) return false;
    const q = search.toLowerCase();
    return (
      t.itemName.toLowerCase().includes(q) ||
      (t.customerName && t.customerName.toLowerCase().includes(q)) ||
      (t.phoneOrNote && t.phoneOrNote.toLowerCase().includes(q))
    );
  });

  return (
    <div className="space-y-4 pb-24">
      {/* Quick Sold / Lend Entry */}
      <div className="bg-white rounded-xl p-4 shadow-sm border border-slate-200 space-y-2.5">
        <h2 className="font-bold text-slate-800 text-sm">Quick Record Sold / Lend</h2>
        <input
          className="w-full border rounded-lg p-2.5 text-sm"
          placeholder="Item / Note (e.g. Sukari 1kg)"
          value={itemName}
          onChange={(e) => setItemName(e.target.value)}
        />
        <div className="grid grid-cols-2 gap-2">
          <input
            type="number"
            className="border rounded-lg p-2.5 text-sm"
            placeholder="Qty"
            value={qty}
            onChange={(e) => setQty(Math.max(1, Number(e.target.value)))}
          />
          <input
            type="number"
            className="border rounded-lg p-2.5 text-sm"
            placeholder="Amount (Ksh)"
            value={amountKsh}
            onChange={(e) => setAmountKsh(e.target.value)}
          />
        </div>
        <div className="grid grid-cols-2 gap-2">
          <input
            className="border rounded-lg p-2.5 text-sm"
            placeholder="Customer (Required for Lend)"
            value={customerName}
            onChange={(e) => setCustomerName(e.target.value)}
          />
          <input
            className="border rounded-lg p-2.5 text-sm"
            placeholder="Phone / Note (Optional)"
            value={phoneOrNote}
            onChange={(e) => setPhoneOrNote(e.target.value)}
          />
        </div>
        <input
          type="datetime-local"
          className="w-full border rounded-lg p-2.5 text-xs text-slate-600"
          value={dateTime}
          onChange={(e) => setDateTime(e.target.value)}
        />

        <div className="grid grid-cols-2 gap-2 pt-1">
          <button
            onClick={() => recordEntry('SOLD')}
            className="bg-emerald-600 text-white font-bold py-3 rounded-xl text-sm flex items-center justify-center gap-1.5"
          >
            <ShoppingBag className="w-4 h-4" /> Sold
          </button>
          <button
            onClick={() => recordEntry('LEND')}
            className="bg-amber-500 text-white font-bold py-3 rounded-xl text-sm flex items-center justify-center gap-1.5"
          >
            <HandCoins className="w-4 h-4" /> Lend
          </button>
        </div>
      </div>

      {/* Filter & Search */}
      <div className="space-y-2">
        <div className="grid grid-cols-3 gap-2 bg-slate-200 p-1 rounded-xl">
          {(['ALL', 'SOLD', 'LEND'] as const).map((tab) => (
            <button
              key={tab}
              onClick={() => setFilter(tab)}
              className={`py-2 rounded-lg text-xs font-bold ${
                filter === tab ? 'bg-slate-800 text-white' : 'text-slate-700'
              }`}
            >
              {tab}
            </button>
          ))}
        </div>

        <div className="relative">
          <Search className="w-4 h-4 text-slate-400 absolute left-3 top-3" />
          <input
            type="text"
            placeholder="Search item, borrower, or note..."
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            className="w-full bg-white border border-slate-200 rounded-xl pl-9 pr-3 py-2.5 text-sm"
          />
        </div>
      </div>

      {/* History List */}
      <div className="space-y-2.5">
        {filtered.map((t) => (
          <div
            key={t.id}
            className="bg-white rounded-xl p-3.5 shadow-sm border border-slate-200 flex items-center justify-between gap-3"
          >
            <div className="space-y-1">
              <div className="flex items-center gap-2">
                <span
                  className={`text-[10px] font-extrabold px-2 py-0.5 rounded uppercase ${
                    t.kind === 'SOLD'
                      ? 'bg-emerald-100 text-emerald-800'
                      : t.settled
                      ? 'bg-slate-200 text-slate-700'
                      : 'bg-amber-100 text-amber-800'
                  }`}
                >
                  {t.kind === 'LEND' && t.settled ? 'LEND • SETTLED' : t.kind}
                </span>
                <span className="text-[11px] text-slate-400">
                  {new Date(t.timestamp).toLocaleString()}
                </span>
              </div>
              <p className="font-bold text-slate-800 text-sm">
                {t.itemName} (×{t.qty})
              </p>
              {t.customerName && (
                <p className="text-xs text-slate-600">
                  Customer: <strong>{t.customerName}</strong>
                  {t.phoneOrNote ? ` • ${t.phoneOrNote}` : ''}
                </p>
              )}
            </div>

            <div className="text-right space-y-1.5">
              <p className="font-extrabold text-slate-900">Ksh {t.amountKsh}</p>
              {t.kind === 'LEND' && !t.settled && (
                <button
                  onClick={() => onSettleLend(t.id)}
                  className="text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1 rounded-lg flex items-center gap-1"
                >
                  <CheckCircle className="w-3 h-3" /> Mark Paid
                </button>
              )}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};
import { useEffect, useState } from 'react';
import { FileText, Package, ScanLine, History } from 'lucide-react';
import {
  BusinessProfile,
  DocumentRecord,
  LineItem,
  ShopGood,
  TransactionRecord,
} from './types';
import {
  loadDocs,
  loadGoods,
  loadProfile,
  loadTxns,
  saveDocs,
  saveGoods,
  saveProfile,
  saveTxns,
} from './utils/storage';
import { DocumentBuilder } from './components/DocumentBuilder';
import { ShopCatalog } from './components/ShopCatalog';
import { OfflineScanner } from './components/OfflineScanner';
import { SoldLendHistory } from './components/SoldLendHistory';

type Tab = 'DOCS' | 'CATALOG' | 'SCAN' | 'HISTORY';

export function App() {
  const [activeTab, setActiveTab] = useState<Tab>('DOCS');
  const [profile, setProfile] = useState<BusinessProfile>({
    name: 'Baraka General Shop',
    phone: '',
    location: '',
    kraPin: '',
  });
  const [goods, setGoods] = useState<ShopGood[]>([]);
  const [docs, setDocs] = useState<DocumentRecord[]>([]);
  const [txns, setTxns] = useState<TransactionRecord[]>([]);
  const [prefilledItems, setPrefilledItems] = useState<LineItem[]>([]);

  useEffect(() => {
    Promise.all([loadProfile(), loadGoods(), loadDocs(), loadTxns()]).then(
      ([p, g, d, t]) => {
        setProfile(p);
        setGoods(g);
        setDocs(d);
        setTxns(t);
      }
    );
  }, []);

  const handleUpdateProfile = (next: BusinessProfile) => {
    setProfile(next);
    saveProfile(next);
  };

  const handleUpdateGoods = (next: ShopGood[]) => {
    setGoods(next);
    saveGoods(next);
  };

  const handleSaveDoc = (doc: DocumentRecord) => {
    const next = [doc, ...docs];
    setDocs(next);
    saveDocs(next);
  };

  const handleAddTxn = (txn: TransactionRecord) => {
    const next = [txn, ...txns];
    setTxns(next);
    saveTxns(next);
  };

  const handleSettleLend = (id: string) => {
    const next = txns.map((t) => (t.id === id ? { ...t, settled: true } : t));
    setTxns(next);
    saveTxns(next);
  };

  const handleQuickAction = (item: ShopGood, action: 'SOLD' | 'LEND' | 'DOC') => {
    if (action === 'DOC') {
      setPrefilledItems([
        {
          id: crypto.randomUUID(),
          description: `${item.name} (${item.unit})`,
          qty: 1,
          unitPrice: item.price,
        },
      ]);
      setActiveTab('DOCS');
      return;
    }

    if (action === 'SOLD') {
      handleAddTxn({
        id: crypto.randomUUID(),
        kind: 'SOLD',
        itemName: `${item.name} (${item.unit})`,
        qty: 1,
        amountKsh: item.price,
        timestamp: new Date().toISOString(),
        settled: true,
      });
      setActiveTab('HISTORY');
      return;
    }

    const borrower = window.prompt(`Borrower name for ${item.name} (Ksh ${item.price}):`);
    if (!borrower) return;
    const note = window.prompt('Optional phone or note:') || undefined;

    handleAddTxn({
      id: crypto.randomUUID(),
      kind: 'LEND',
      itemName: `${item.name} (${item.unit})`,
      qty: 1,
      amountKsh: item.price,
      customerName: borrower,
      phoneOrNote: note,
      timestamp: new Date().toISOString(),
      settled: false,
    });
    setActiveTab('HISTORY');
  };

  return (
    <div className="min-h-screen max-w-md mx-auto bg-slate-50 flex flex-col">
      {/* Header */}
      <header className="bg-emerald-700 text-white px-4 py-3.5 shadow-sm sticky top-0 z-10 flex items-center justify-between">
        <div>
          <h1 className="font-extrabold text-base tracking-tight">Duka Risiti & Stock</h1>
          <p className="text-[11px] text-emerald-100">Offline-First Shop Companion</p>
        </div>
        <span className="text-[10px] font-bold bg-emerald-800 px-2.5 py-1 rounded-full">
          LOCAL DB
        </span>
      </header>

      {/* Main Content */}
      <main className="flex-1 p-4">
        {activeTab === 'DOCS' && (
          <DocumentBuilder
            profile={profile}
            onSaveProfile={handleUpdateProfile}
            docs={docs}
            onSaveDoc={handleSaveDoc}
            prefilledItems={prefilledItems}
            onClearPrefilled={() => setPrefilledItems([])}
          />
        )}
        {activeTab === 'CATALOG' && (
          <ShopCatalog
            goods={goods}
            onSaveGoods={handleUpdateGoods}
            onQuickAction={handleQuickAction}
          />
        )}
        {activeTab === 'SCAN' && (
          <OfflineScanner
            goods={goods}
            onSaveNewGood={(g) => handleUpdateGoods([g, ...goods])}
            onQuickAction={handleQuickAction}
          />
        )}
        {activeTab === 'HISTORY' && (
          <SoldLendHistory
            txns={txns}
            onSettleLend={handleSettleLend}
            onAddQuickTxn={handleAddTxn}
          />
        )}
      </main>

      {/* Bottom Navigation */}
      <nav className="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-white border-t border-slate-200 grid grid-cols-4 py-2 px-1 z-20">
        {[
          { id: 'DOCS', label: 'Docs', icon: FileText },
          { id: 'CATALOG', label: 'Goods', icon: Package },
          { id: 'SCAN', label: 'Scan', icon: ScanLine },
          { id: 'HISTORY', label: 'Sold/Lend', icon: History },
        ].map(({ id, label, icon: Icon }) => {
          const active = activeTab === id;
          return (
            <button
              key={id}
              onClick={() => setActiveTab(id as Tab)}
              className={`flex flex-col items-center justify-center py-1.5 rounded-xl text-xs font-bold transition ${
                active ? 'text-emerald-700 bg-emerald-50' : 'text-slate-500'
              }`}
            >
              <Icon className="w-5 h-5 mb-0.5" />
              {label}
            </button>
          );
        })}
      </nav>
    </div>
  );
}

export default App;
