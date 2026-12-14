# المجلس المصغّر: جولة افتراضية

صفحة تجوال داخل المجلس المصغّر، مبنية على Gaussian Splat ويعرضها Spark (Three.js)، ومعها جولة 360° احتياطية.

- النمذجة: Sculta 0.4.6، والرندر: Blender Cycles 5.3.1، وتدريب الـ Splat: Brush 0.3.0
- الأصول: CC0 من Poly Haven و ambientCG و ShareTextures و mint.gg
- المكتبات: three.js 0.180 (MIT) و Spark 2.4.0 (MIT)، والتراخيص في `lib/`
- **الواقع المعزز** (`ar.html`): يشتغل بـ model-viewer 4.4 (Apache-2.0)، ويفتح AR Quick Look في الآيفون، وWebXR/ARCore في أندرويد. فيه نمطين:
  - داخل الغرفة بالمقاس الحقيقي ١:١.
  - مجسم بدون سقف بمقياس ١:١٥ مع أزرار تدوير.
  الإضاءة مخبوزة (Baked) في الخامات من Cycles، والهندسة مضغوطة بـ meshoptimizer (MIT).
