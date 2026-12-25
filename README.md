# LAB 22 — مختبر الهندسة البصرية والفوتونيات | Optical Engineering & Photonics Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-optics-photonics/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-optics-photonics
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بحسابات حقيقية لحظية ولوحة تحكم بـ14 مؤشراً حياً، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية. كل نموذج مبسط أو تقريبي موسوم صراحة وحدوده موثقة في قسم النظرية داخل الصفحة وفي `docs/REFERENCES.md` — لا قياسات حقيقية مدّعاة، والعيّنة الاصطناعية موسومة.

An interactive bilingual (Arabic RTL / English LTR) university lab with real live calculations, a 14-indicator live dashboard, and an in-page Sabouna AI assistant that answers locally from your live data. Every simplified or approximate model is explicitly labelled with documented limits in the in-page theory section and `docs/REFERENCES.md` — no real measurements are claimed, and the synthetic sample is labelled.

## الوحدات | Modules

1. **الانكسار وفريسنل | Refraction & Fresnel** — سنيل، زاوية حرجة وانعكاس كلي، Rs/Rp/R، بروستر، سرعة طور. Snell, critical angle/TIR, Rs/Rp/R, Brewster, phase velocity.
2. **عدسة رقيقة وتصوير | Thin lens & imaging** — di، تكبير، ديوبتر، f-number، قرص Airy، حد رايلي، عمق مجال وفرط بؤري مبسطين موسومين (عمق المجال — مع تحذير عند do≤f). di, magnification, dioptres, f-number, Airy disk, Rayleigh limit, labelled simplified DOF/hyperfocal (DOF shown as — with a warning for do≤f).
3. **حيود وتداخل ومحززة | Diffraction, interference & grating** — أول حد أدنى، تباعد هدب Δy=λL/d (تقريب زاوية صغيرة موسوم)، زاوية محززة، قدرة فصل mN وΔλ (— عند رتبة غير منتشرة mλ>d)، نمط sinc²·cos². First minimum, fringe spacing Δy=λL/d (labelled small-angle approximation), grating angle, resolving power mN and Δλ (— for a non-propagating order mλ>d), sinc²·cos² pattern.
4. **حزمة غاوسية وليزر | Gaussian beam & laser** — مدى رايلي، w(z)، تباعد، انحناء R(z)، شدة ذروة، طور غوي. Rayleigh range, w(z), divergence, R(z), peak intensity, Gouy phase.
5. **ليف بصري | Optical fibre** — NA، زاوية قبول (مقصوصة وموسومة 90° عند NA≥1)، رقم V، أنماط تقريبية موسومة V²/2، قطع أحادي النمط، خسارة dB وخرج. NA, acceptance angle (clipped and labelled 90° when NA≥1), V-number, labelled approx. modes V²/2, single-mode cutoff, dB loss and output.
6. **غشاء رقيق وتماسك | Thin film & coherence** — انعكاسية دقيقة مركبة، رتبة تداخل، ربع موجة موسومة (عمودي)، طور سطحين بتبسيط شبه عمودي موسوم، طول تماسك λ²/Δλ، هدب مايكلسون. Exact complex reflectance, interference order, labelled quarter-wave (normal incidence), labelled near-normal two-surface phase simplification, coherence λ²/Δλ, Michelson fringes.
7. **إشعاعية وكاشف | Radiometry & detector** — إشعاعية، فوتونات، استجابية QE·eλ/(hc)، تيار ضوئي، ضوضاء طلقة، SNR، وNEP طلقي داخل عرض النطاق B (وأيضاً W/√Hz)، فين، ستيفان–بولتزمان، طيف بلانك. Irradiance, photons, responsivity, photocurrent, shot noise, SNR, shot-noise NEP within bandwidth B (also W/√Hz), Wien, Stefan–Boltzmann, Planck spectrum.
8. **طيف من CSV | Spectrum from CSV** — `wavelength_nm,value` بتحقق صارم (عدد عشري/علمي فقط؛ يُرفض hex/binary، والاقتباس القياسي مقبول، وأرقام الصفوف فيزيائية، وحد لصق 200000 حرف): ذروة، FWHM باستيفاء خطي مع تحذير قمم متعددة/ذروة مكررة، مساحة شبه منحرف، متوسط/انحراف، ومركز ثقل مرجح بالتكامل شبه المنحرف ∫λv dλ/∫v dλ. وسم العيّنة الاصطناعية ببصمة نص العينة: يبقى عند إعادة تحليل نفس النص ولا يلتصق ببيانات معدّلة، وتبديل اللغة لا يعيد التحليل. Strictly validated (strict decimal/scientific numbers only; hex/binary rejected, standard CSV quoting accepted, physical row numbers, 200000-character paste limit): peak, FWHM by linear interpolation with multiple/repeated-peak warnings, trapezoidal area, mean/std, and trapezoidal-integral-weighted centroid ∫λv dλ/∫v dλ. The synthetic-sample label uses a sample-text fingerprint: it survives re-analysing the same text, never sticks to edited data, and language switching does not re-analyse.

## طريقة الاستخدام | How to use

1. افتح المعاينة الحية وابدأ بلوحة التحكم: 14 مؤشراً حياً من الوحدات السبع الأولى. Open the live preview and start at the dashboard: 14 live indicators from the first seven modules.
2. غيّر أي مدخل (لكل مدخل حدود min/max وقيمة احتياطية آمنة عند الإدخال الخاطئ) وستتحدث النتائج والرسوم والتحذيرات فوراً. Change any input (each has min/max limits and a safe fallback on invalid entry); results, charts and warnings update instantly.
3. جرّب الانعكاس الكلي بجعل n1>n2 ورفع زاوية السقوط فوق الحرجة، والصورة الافتراضية بجعل do<f، ورتبة محززة ممنوعة mλ>d. Try TIR with n1>n2 above the critical angle, a virtual image with do<f, and a forbidden grating order mλ>d.
4. في وحدة CSV الصق أو ارفع طيفاً `wavelength_nm,value` (نفاذية/انعكاسية ٪، حتى 500 صف) أو جرّب العيّنة الاصطناعية الموسومة. In the CSV module paste or upload a `wavelength_nm,value` spectrum (% transmittance/reflectance, up to 500 rows) or try the labelled synthetic sample.
5. صدّر النتائج CSV/JSON (منظّفة من حقن الصيغ وبلا NaN/Infinity، ومدخلات بوحدات في الاسم، ومع علم `valid` وتعريفه الكامل `valid_definition` وأسباب عدم الصلاحية `invalid_reasons`)، واسأل صابونة AI عن بياناتك الحية من الزر الأحمر. Export results as CSV/JSON (formula-injection sanitised, no NaN/Infinity, inputs named with units, with a `valid` flag, its full `valid_definition`, and `invalid_reasons`), and ask Sabouna AI about your live data from the red button.
6. بدّل اللغة عربي/English من أعلى الصفحة — كل شيء يتبدل بما فيه الجداول والتحذيرات والمساعدة. Switch Arabic/English at the top — everything switches, including tables, warnings and the assistant.

## تعريف `valid` في التصدير | Export `valid` definition

`valid=true` فقط عندما: لا مدخلات مصححة إلى الحد/الافتراضية، وm وN صحيحان، والليف موجّه مع NA<1، ورتبة المحززة منتشرة مع m>0، وa<d، ويوجد حد أدنى أول، وdo>f (عمق مجال معرّف)، وSNR معرّفة، ولا انعكاس كلي في الغشاء، والنموذج الغاوسي المحوري صالح، وCSV محلل بلا رفض/قِدَم وبـFWHM محصور وبلا قمم متعددة/مكررة. العيّنة الاصطناعية موسومة منفصلاً (`csv_result_synthetic`) ولا تبطل الصلاحية وحدها. التعريف نفسه داخل التصدير في `valid_definition` والأسباب في `invalid_reasons`.

`valid=true` only when: no clamped/defaulted inputs, integer m/N, fibre guiding with NA<1, propagating grating order with m>0, a<d, first minimum exists, do>f (DOF defined), SNR defined, no film TIR, paraxial Gaussian valid, and CSV analysed without rejection/staleness, bracketed FWHM and no multiple/repeated peaks. Synthetic CSV is flagged separately (`csv_result_synthetic`) and does not by itself invalidate. The same definition is in the export as `valid_definition`, with reasons in `invalid_reasons`.

## المعادلات والحدود | Equations & limits

المعادلات الكاملة وحدود كل نموذج في قسم «النظرية والمراجع وحدود النموذج» داخل الصفحة. باختصار: فريسنل لوسطين عديمي الامتصاص بلا تشتت n(λ)؛ عدسة رقيقة محورية بلا زيوغ وعمق مجال مبسط موسوم بدائرة تشوش = البكسل؛ حيود فراونهوفر ومحززة بمسافة d نفسها؛ حزمة غاوسية محورية M²؛ ليف خطوة-مؤشر وأنماط V²/2 تقريبية موسومة؛ غشاء واحد متماسك وطول تماسك تقريبي موسوم؛ كاشف بضوضاء طلقة فقط فـSNR حد متفائل موسوم؛ جسم أسود مثالي بانبعاثية 1.

Full equations and per-model limits are in the in-page “Theory, references & model limits” section. In short: Fresnel for lossless media without dispersion n(λ); paraxial thin lens without aberrations, labelled simplified DOF with circle of confusion = pixel; Fraunhofer diffraction, grating sharing spacing d; paraxial M² Gaussian beam; step-index fibre with labelled approx. V²/2 modes; one coherent film, labelled approximate coherence length; shot-noise-only detector so SNR is a labelled optimistic bound; ideal blackbody with emissivity 1.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: +17633422732 · +447576061496

## الترخيص | License

MIT — see `LICENSE`. المراجع | References: `docs/REFERENCES.md` (Hecht; Saleh & Teich; Born & Wolf; Siegman; Keiser).
