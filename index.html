export async function onRequestPost(context) {
  try {
    const { imageBase64, mode, catalog } = await context.request.json();
    const apiKey = context.env.GEMINI_API_KEY;

    const prompt = mode === 'notebook'
      ? `Extract all handwritten items, quantities, and unit prices from this notebook photo. Return ONLY valid JSON: {"items":[{"name":"string","qty":number,"price":number}]}`
      : `Identify the main retail product in this photo. Compare against this shop catalog if relevant: ${JSON.stringify(catalog)}. Return ONLY valid JSON: {"name":"string","suggestedPrice":number}`;

    const response = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`,
      {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{
            parts: [
              { text: prompt },
              { inline_data: { mime_type: 'image/jpeg', data: imageBase64.split(',')[1] } }
            ]
          }]
        })
      }
    );

    const data = await response.json();
    const rawText = data.candidates?.[0]?.content?.parts?.[0]?.text || '{}';
    const cleanJson = rawText.replace(/```json|```/g, '').trim();

    return new Response(cleanJson, {
      headers: { 'Content-Type': 'application/json' }
    });
  } catch (err) {
    return new Response(JSON.stringify({ error: err.message }), { status: 500 });
  }
}
