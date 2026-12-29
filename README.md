Last updated: 2026-12-06

# مكتبة scriptconv للغة APL

مكتبة scriptconv للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `scriptconv`.

## التثبيت

```
عمار مكتبة تحميل scriptconv
```

أو من داخل مشروعك:

```apl
استورد scriptconv
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `scriptconv`، فلازم تكون متسطبة:

```
pip install scriptconv
```

## الكلمات اللي بتضيفها

**279 عنصراً عربياً** (الدوال: 199، الثوابت: 80).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سكريبتكونف_ترانسليت_ديكومبوس_هانجول` | `scriptconv.translit.decompose_hangul` | دالة |
| `سكريبتكونف_ترانسليت_كانا_إلى_هيرا` | `scriptconv.translit.kana_to_hira` | دالة |
| `سكريبتكونف_ترانسليت_هيرا_إلى_كانا` | `scriptconv.translit.hira_to_kana` | دالة |
| `سكريبتكونف_جراف_ريبريسينتاتيون` | `scriptconv.graph.Representation` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف` | `scriptconv.graph.ConversionGraph` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_انسخ` | `scriptconv.graph.ConversionGraph.copy` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_راوت` | `scriptconv.graph.ConversionGraph.route` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_ريجيستير` | `scriptconv.graph.ConversionGraph.register` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_كان_كونفيرت` | `scriptconv.graph.ConversionGraph.can_convert` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_كونفيرت` | `scriptconv.graph.ConversionGraph.convert` | دالة |
| `سكريبتكونف_جراف_كونفيرسيون_جراف_مدّد` | `scriptconv.graph.ConversionGraph.extend` | دالة |
| `سكريبتكونف_جراف_يدج` | `scriptconv.graph.Edge` | دالة |
| `سكريبتكونف_ريدينجس_إلى_بوبوموفو` | `scriptconv.readings.to_bopomofo` | دالة |
| `سكريبتكونف_ريدينجس_إلى_بينين` | `scriptconv.readings.to_pinyin` | دالة |
| `سكريبتكونف_ريدينجس_إلى_كاتاكانا` | `scriptconv.readings.to_katakana` | دالة |
| `سكريبتكونف_ريدينجس_إلى_هيراجانا` | `scriptconv.readings.to_hiragana` | دالة |
| `سكريبتكونف_ريدينجس_توكينس` | `scriptconv.readings.tokens` | دالة |
| `سكريبتكونف_ريدينجس_ريدينج_توكين` | `scriptconv.readings.ReadingToken` | دالة |
| `سكريبتكونف_سكريبتس_أساس_ديريكتيون` | `scriptconv.scripts.base_direction` | دالة |
| `سكريبتكونف_سكريبتس_حرف_سكريبت` | `scriptconv.scripts.char_script` | دالة |
| `سكريبتكونف_سكريبتس_ديتيكت_سكريبت` | `scriptconv.scripts.detect_script` | دالة |
| `سكريبتكونف_سكريبتس_سكريبت` | `scriptconv.scripts.Script` | دالة |
| `سكريبتكونف_سكريبتس_سكريبت_إلى_لانجس` | `scriptconv.scripts.script_to_langs` | دالة |
| `سكريبتكونف_سكريبتس_سكريبت_ديستريبوتيون` | `scriptconv.scripts.script_distribution` | دالة |
| `سكريبتكونف_سكريبتس_سكريبت_رونس` | `scriptconv.scripts.script_runs` | دالة |
| `سكريبتكونف_سكريبتس_لانج_إلى_سكريبت` | `scriptconv.scripts.lang_to_script` | دالة |
| `سكريبتكونف_سكريبتس_نورماليز_سكريبت_تاج` | `scriptconv.scripts.normalize_script_tag` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير` | `scriptconv.phonemizers.base.BasePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_أضف_دياكريتيكس` | `scriptconv.phonemizers.base.BasePhonemizer.add_diacritics` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_احذف_بونكتواتيون` | `scriptconv.phonemizers.base.BasePhonemizer.remove_punctuation` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_تاشكيل` | `scriptconv.phonemizers.base.BasePhonemizer.tashkeel` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_طابق_لانج` | `scriptconv.phonemizers.base.BasePhonemizer.match_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_فونيميز` | `scriptconv.phonemizers.base.BasePhonemizer.phonemize` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_فونيميز_إلى_قائمة` | `scriptconv.phonemizers.base.BasePhonemizer.phonemize_to_list` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_فونيميز_كسول` | `scriptconv.phonemizers.base.BasePhonemizer.phonemize_lazy` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.base.BasePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_أساس_فونيميزير_مقطع_نص` | `scriptconv.phonemizers.base.BasePhonemizer.chunk_text` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_جرافيم_فونيميزير` | `scriptconv.phonemizers.base.GraphemePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_جرافيم_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.base.GraphemePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_ونيكود_كوديبوينت_فونيميزير` | `scriptconv.phonemizers.base.UnicodeCodepointPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_أساس_ونيكود_كوديبوينت_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.base.UnicodeCodepointPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_اربتوك_فونيميزير` | `scriptconv.phonemizers.ar.ArbtokPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_اربتوك_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ar.ArbtokPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_اربتوك_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ar.ArbtokPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_مانتوق_فونيميزير` | `scriptconv.phonemizers.ar.MantoqPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_مانتوق_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ar.MantoqPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_ار_مانتوق_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ar.MantoqPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_بارانكوينهو_فونيميزير` | `scriptconv.phonemizers.pt.BarranquenhoPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_بارانكوينهو_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.pt.BarranquenhoPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_بارانكوينهو_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.pt.BarranquenhoPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_توجافون_فونيميزير` | `scriptconv.phonemizers.pt.TugaphonePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_توجافون_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.pt.TugaphonePhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_بت_توجافون_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.pt.TugaphonePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_افتح_J_تاكل_فونيميزير` | `scriptconv.phonemizers.ja.OpenJTaklPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_افتح_J_تاكل_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ja.OpenJTaklPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_افتح_J_تاكل_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ja.OpenJTaklPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_بي_كاكاسي_فونيميزير` | `scriptconv.phonemizers.ja.PyKakasiPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_بي_كاكاسي_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ja.PyKakasiPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_بي_كاكاسي_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ja.PyKakasiPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_كوتليت_فونيميزير` | `scriptconv.phonemizers.ja.CutletPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_كوتليت_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ja.CutletPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_جا_كوتليت_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ja.CutletPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_جل_كوتوفيا_فونيميزير` | `scriptconv.phonemizers.gl.CotoviaPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_جل_كوتوفيا_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.gl.CotoviaPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_جل_كوتوفيا_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.gl.CotoviaPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ريجيستري_جلب_فونيميزير` | `scriptconv.phonemizers.registry.get_phonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ريجيستري_جلب_فونيميزير_كلاس` | `scriptconv.phonemizers.registry.get_phonemizer_class` | دالة |
| `سكريبتكونف_فونيميزيرس_ريجيستري_ريجيستير` | `scriptconv.phonemizers.registry.register` | دالة |
| `سكريبتكونف_فونيميزيرس_ريجيستري_فونيميز` | `scriptconv.phonemizers.registry.phonemize` | دالة |
| `سكريبتكونف_فونيميزيرس_ريجيستري_فونيميزير_فور_لانج` | `scriptconv.phonemizers.registry.phonemizer_for_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_G_2_ب_C_فونيميزير` | `scriptconv.phonemizers.zh.G2pCPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_G_2_ب_C_فونيميزير_جلب_بينين` | `scriptconv.phonemizers.zh.G2pCPhonemizer.get_pinyin` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_G_2_ب_M_فونيميزير` | `scriptconv.phonemizers.zh.G2pMPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_G_2_ب_M_فونيميزير_جلب_بينين` | `scriptconv.phonemizers.zh.G2pMPhonemizer.get_pinyin` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير_إلى_يبا` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer.to_ipa` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير_جلب_بينين` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer.get_pinyin` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير_فونيميز_إلى_قائمة` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer.phonemize_to_list` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_أساس_تشينيس_بينين_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.zh.BaseChinesePinyinPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_بيبينين_فونيميزير` | `scriptconv.phonemizers.zh.PypinyinPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_بيبينين_فونيميزير_جلب_بينين` | `scriptconv.phonemizers.zh.PypinyinPhonemizer.get_pinyin` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_جيبا_فونيميزير` | `scriptconv.phonemizers.zh.JiebaPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_جيبا_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.zh.JiebaPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_جيبا_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.zh.JiebaPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_كسبينين_فونيميزير` | `scriptconv.phonemizers.zh.XpinyinPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_زه_كسبينين_فونيميزير_جلب_بينين` | `scriptconv.phonemizers.zh.XpinyinPhonemizer.get_pinyin` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير` | `scriptconv.phonemizers.shami.ShamiPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.shami.ShamiPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير_فونيميز` | `scriptconv.phonemizers.shami.ShamiPhonemizer.phonemize` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.shami.ShamiPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير_فونيميز_ويث_لانجواج_يدس` | `scriptconv.phonemizers.shami.ShamiPhonemizer.phonemize_with_language_ids` | دالة |
| `سكريبتكونف_فونيميزيرس_شامي_شامي_فونيميزير_فونيميز_ويث_لانجواج_يدس_كسول` | `scriptconv.phonemizers.shami.ShamiPhonemizer.phonemize_with_language_ids_lazy` | دالة |
| `سكريبتكونف_فونيميزيرس_فا_بيرسيان_فونيميزير` | `scriptconv.phonemizers.fa.PersianPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_فا_بيرسيان_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.fa.PersianPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_فا_بيرسيان_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.fa.PersianPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_في_VI_فونيم_فونيميزير` | `scriptconv.phonemizers.vi.VIPhonemePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_في_VI_فونيم_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.vi.VIPhonemePhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_في_VI_فونيم_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.vi.VIPhonemePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_G_2_PK_فونيميزير` | `scriptconv.phonemizers.ko.G2PKPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_G_2_PK_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ko.G2PKPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_G_2_PK_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ko.G2PKPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_كو_G_2_P_فونيميزير` | `scriptconv.phonemizers.ko.KoG2PPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_كو_G_2_P_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.ko.KoG2PPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_كو_كو_G_2_P_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.ko.KoG2PPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ترانسفون_فونيميزير` | `scriptconv.phonemizers.mul.TransphonePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ترانسفون_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.TransphonePhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ترانسفون_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.TransphonePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_تشارسيو_فونيميزير` | `scriptconv.phonemizers.mul.CharsiuPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_تشارسيو_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.CharsiuPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_تشارسيو_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.CharsiuPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جروت_فونيميزير` | `scriptconv.phonemizers.mul.GruutPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جروت_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.GruutPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جروت_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.GruutPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جوروت_فونيميزير` | `scriptconv.phonemizers.mul.GoruutPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جوروت_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.GoruutPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_جوروت_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.GoruutPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_حسب_T_5_فونيميزير` | `scriptconv.phonemizers.mul.ByT5Phonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_حسب_T_5_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.ByT5Phonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_حسب_T_5_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.ByT5Phonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ماك_سيسيون` | `scriptconv.phonemizers.mul.make_session` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميرانديس_فونيميزير` | `scriptconv.phonemizers.mwl.MirandesePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميرانديس_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mwl.MirandesePhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميرانديس_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mwl.MirandesePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_جا_فونيميزير` | `scriptconv.phonemizers.mul.MisakiJaPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_زه_فونيميزير` | `scriptconv.phonemizers.mul.MisakiZhPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_فونيميزير` | `scriptconv.phonemizers.mul.MisakiPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.MisakiPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.MisakiPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_في_فونيميزير` | `scriptconv.phonemizers.mul.MisakiViPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_كو_فونيميزير` | `scriptconv.phonemizers.mul.MisakiKoPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_ميساكي_ين_فونيميزير` | `scriptconv.phonemizers.mul.MisakiEnPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يبيتران_فونيميزير` | `scriptconv.phonemizers.mul.EpitranPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يبيتران_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.EpitranPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يبيتران_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.EpitranPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يسبيك_خطأ` | `scriptconv.phonemizers.mul.EspeakError` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يسبيك_فونيميزير` | `scriptconv.phonemizers.mul.EspeakPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يسبيك_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.mul.EspeakPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_يسبيك_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.mul.EspeakPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_هي_فونيكود_فونيميزير` | `scriptconv.phonemizers.he.PhonikudPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_هي_فونيكود_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.he.PhonikudPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_هي_فونيكود_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.he.PhonikudPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_و_2_يبا_ورثوجرافي_2_IPA_فونيميزير` | `scriptconv.phonemizers.o2ipa.Orthography2IPAPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_و_2_يبا_ورثوجرافي_2_IPA_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.o2ipa.Orthography2IPAPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_و_2_يبا_ورثوجرافي_2_IPA_فونيميزير_سوبورتيد_لانجس` | `scriptconv.phonemizers.o2ipa.Orthography2IPAPhonemizer.supported_langs` | دالة |
| `سكريبتكونف_فونيميزيرس_و_2_يبا_ورثوجرافي_2_IPA_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.o2ipa.Orthography2IPAPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_G_2_P_ين_فونيميزير` | `scriptconv.phonemizers.en.G2PEnPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_G_2_P_ين_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.en.G2PEnPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_G_2_P_ين_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.en.G2PEnPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_افتح_فونيميزير` | `scriptconv.phonemizers.en.OpenPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_افتح_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.en.OpenPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_افتح_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.en.OpenPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_ديب_فونيميزير` | `scriptconv.phonemizers.en.DeepPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_ديب_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.en.DeepPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_ين_ديب_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.en.DeepPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت` | `scriptconv.phonemizers.enums.Alphabet` | دالة |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير` | `scriptconv.phonemizers.enums.Phonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_اهو_TTS_فونيميزير` | `scriptconv.phonemizers.eu.AhoTTSPhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_اهو_TTS_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.eu.AhoTTSPhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_اهو_TTS_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.eu.AhoTTSPhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_يوسكافون_فونيميزير` | `scriptconv.phonemizers.eu.EuskaphonePhonemizer` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_يوسكافون_فونيميزير_جلب_لانج` | `scriptconv.phonemizers.eu.EuskaphonePhonemizer.get_lang` | دالة |
| `سكريبتكونف_فونيميزيرس_يو_يوسكافون_فونيميزير_فونيميز_نص` | `scriptconv.phonemizers.eu.EuskaphonePhonemizer.phonemize_string` | دالة |
| `سكريبتكونف_كانجي_إلى_كانجي` | `scriptconv.cangjie.to_cangjie` | دالة |
| `سكريبتكونف_كانجي_كانجي_كود` | `scriptconv.cangjie.cangjie_code` | دالة |
| `سكريبتكونف_كونفينتيونس_ابلي` | `scriptconv.conventions.apply` | دالة |
| `سكريبتكونف_كونفينتيونس_ترانسيتيون` | `scriptconv.conventions.Transition` | دالة |
| `سكريبتكونف_كونفينتيونس_ديتيكت` | `scriptconv.conventions.detect` | دالة |
| `سكريبتكونف_كونفينتيونس_ريستيل` | `scriptconv.conventions.restyle` | دالة |
| `سكريبتكونف_كونفينتيونس_ستريب` | `scriptconv.conventions.strip` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون` | `scriptconv.conventions.Convention` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون_ابلي` | `scriptconv.conventions.Convention.apply` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون_ترانسيتيون` | `scriptconv.conventions.Convention.transition` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون_ديتيكت` | `scriptconv.conventions.Convention.detect` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون_ريستيل` | `scriptconv.conventions.Convention.restyle` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيون_ستريب` | `scriptconv.conventions.Convention.strip` | دالة |
| `سكريبتكونف_كونفينتيونس_كونفينتيونس_فور` | `scriptconv.conventions.conventions_for` | دالة |
| `سكريبتكونف_نوتاتيون_ارابيك_إلى_بوكوالتير` | `scriptconv.notation.arabic_to_buckwalter` | دالة |
| `سكريبتكونف_نوتاتيون_اربا_إلى_يبا` | `scriptconv.notation.arpa_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_بوكوالتير_إلى_ارابيك` | `scriptconv.notation.buckwalter_to_arabic` | دالة |
| `سكريبتكونف_نوتاتيون_رف_إلى_يبا` | `scriptconv.notation.rfe_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_كان_كونفيرت` | `scriptconv.notation.can_convert` | دالة |
| `سكريبتكونف_نوتاتيون_كسامبا_إلى_يبا` | `scriptconv.notation.xsampa_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_كوتوفيا_إلى_يبا` | `scriptconv.notation.cotovia_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_كونفيرت` | `scriptconv.notation.convert` | دالة |
| `سكريبتكونف_نوتاتيون_كونفيرت_باتش` | `scriptconv.notation.convert_batch` | دالة |
| `سكريبتكونف_نوتاتيون_كيرشينباوم_إلى_يبا` | `scriptconv.notation.kirshenbaum_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_لوكس_ليك_يبا` | `scriptconv.notation.looks_like_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_ليكسيكوي_إلى_يبا` | `scriptconv.notation.lexique_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_مانتوق_إلى_يبا` | `scriptconv.notation.mantoq_to_ipa` | دالة |
| `سكريبتكونف_نوتاتيون_نوتاتيون` | `scriptconv.notation.Notation` | دالة |
| `سكريبتكونف_نوتاتيون_نوتاتيون_معلومات` | `scriptconv.notation.NotationInfo` | دالة |
| `سكريبتكونف_نوتاتيون_ونكنون_سيمبول_خطأ` | `scriptconv.notation.UnknownSymbolError` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_اربا` | `scriptconv.notation.ipa_to_arpa` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_رف` | `scriptconv.notation.ipa_to_rfe` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_كسامبا` | `scriptconv.notation.ipa_to_xsampa` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_كوتوفيا` | `scriptconv.notation.ipa_to_cotovia` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_كيرشينباوم` | `scriptconv.notation.ipa_to_kirshenbaum` | دالة |
| `سكريبتكونف_نوتاتيون_يبا_إلى_ليكسيكوي` | `scriptconv.notation.ipa_to_lexique` | دالة |
| `سكريبتكونف_فونيميزيرس_مول_TYPE_تشيكينج` | `scriptconv.phonemizers.mul.TYPE_CHECKING` | ثابت |
| `سكريبتكونف_فونيميزيرس_مول_حسب_T_5_فونيميزير_توكينيزير_إعداد_URL` | `scriptconv.phonemizers.mul.ByT5Phonemizer.TOKENIZER_CONFIG_URL` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_ARPA` | `scriptconv.phonemizers.enums.Alphabet.ARPA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_ERAAB` | `scriptconv.phonemizers.enums.Alphabet.ERAAB` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_HANZI` | `scriptconv.phonemizers.enums.Alphabet.HANZI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_HIRA` | `scriptconv.phonemizers.enums.Alphabet.HIRA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_IPA` | `scriptconv.phonemizers.enums.Alphabet.IPA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_KANA` | `scriptconv.phonemizers.enums.Alphabet.KANA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_NIHON` | `scriptconv.phonemizers.enums.Alphabet.NIHON` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_RFE` | `scriptconv.phonemizers.enums.Alphabet.RFE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_SAMPA` | `scriptconv.phonemizers.enums.Alphabet.SAMPA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_بوبوموفو` | `scriptconv.phonemizers.enums.Alphabet.BOPOMOFO` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_بوكوالتير` | `scriptconv.phonemizers.enums.Alphabet.BUCKWALTER` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_بينين` | `scriptconv.phonemizers.enums.Alphabet.PINYIN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_جرافيميس` | `scriptconv.phonemizers.enums.Alphabet.GRAPHEMES` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_كانجي` | `scriptconv.phonemizers.enums.Alphabet.CANGJIE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_كسامبا` | `scriptconv.phonemizers.enums.Alphabet.XSAMPA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_كوتوفيا` | `scriptconv.phonemizers.enums.Alphabet.COTOVIA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_كونري` | `scriptconv.phonemizers.enums.Alphabet.KUNREI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_مانتوق` | `scriptconv.phonemizers.enums.Alphabet.MANTOQ` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_هانجول` | `scriptconv.phonemizers.enums.Alphabet.HANGUL` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_هيبورن` | `scriptconv.phonemizers.enums.Alphabet.HEPBURN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_الفابيت_ونيكود` | `scriptconv.phonemizers.enums.Alphabet.UNICODE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_BYT5` | `scriptconv.phonemizers.enums.Phonemizer.BYT5` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_G2PC` | `scriptconv.phonemizers.enums.Phonemizer.G2PC` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_G2PEN` | `scriptconv.phonemizers.enums.Phonemizer.G2PEN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_G2PFA` | `scriptconv.phonemizers.enums.Phonemizer.G2PFA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_G2PK` | `scriptconv.phonemizers.enums.Phonemizer.G2PK` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_G2PM` | `scriptconv.phonemizers.enums.Phonemizer.G2PM` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_GRUUT` | `scriptconv.phonemizers.enums.Phonemizer.GRUUT` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_JIEBA` | `scriptconv.phonemizers.enums.Phonemizer.JIEBA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_SHAMI` | `scriptconv.phonemizers.enums.Phonemizer.SHAMI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_اربتوك` | `scriptconv.phonemizers.enums.Phonemizer.ARBTOK` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_اهوتس` | `scriptconv.phonemizers.enums.Phonemizer.AHOTTS` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_بارانكوينهو` | `scriptconv.phonemizers.enums.Phonemizer.BARRANQUENHO` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_بيبينين` | `scriptconv.phonemizers.enums.Phonemizer.PYPINYIN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_بيكاكاسي` | `scriptconv.phonemizers.enums.Phonemizer.PYKAKASI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ترانسفون` | `scriptconv.phonemizers.enums.Phonemizer.TRANSPHONE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_تشارسيو` | `scriptconv.phonemizers.enums.Phonemizer.CHARSIU` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_توجافون` | `scriptconv.phonemizers.enums.Phonemizer.TUGAPHONE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_جرافيميس` | `scriptconv.phonemizers.enums.Phonemizer.GRAPHEMES` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_جوروت` | `scriptconv.phonemizers.enums.Phonemizer.GORUUT` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ديبفونيميزير` | `scriptconv.phonemizers.enums.Phonemizer.DEEPPHONEMIZER` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_فونيكود` | `scriptconv.phonemizers.enums.Phonemizer.PHONIKUD` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_فيفونيم` | `scriptconv.phonemizers.enums.Phonemizer.VIPHONEME` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_كسبينين` | `scriptconv.phonemizers.enums.Phonemizer.XPINYIN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_كوتليت` | `scriptconv.phonemizers.enums.Phonemizer.CUTLET` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_كوتوفيا` | `scriptconv.phonemizers.enums.Phonemizer.COTOVIA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_كوج2بك` | `scriptconv.phonemizers.enums.Phonemizer.KOG2PK` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_مانتوق` | `scriptconv.phonemizers.enums.Phonemizer.MANTOQ` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميرانديس` | `scriptconv.phonemizers.enums.Phonemizer.MIRANDESE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي_EN` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI_EN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي_JA` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI_JA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي_KO` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI_KO` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي_VI` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI_VI` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ميساكي_ZH` | `scriptconv.phonemizers.enums.Phonemizer.MISAKI_ZH` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_وبينجتالك` | `scriptconv.phonemizers.enums.Phonemizer.OPENJTALK` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_وبينفونيميزير` | `scriptconv.phonemizers.enums.Phonemizer.OPENPHONEMIZER` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ورثوجرافي2يبا` | `scriptconv.phonemizers.enums.Phonemizer.ORTHOGRAPHY2IPA` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_ونيكود` | `scriptconv.phonemizers.enums.Phonemizer.UNICODE` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_يبيتران` | `scriptconv.phonemizers.enums.Phonemizer.EPITRAN` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_يسبيك` | `scriptconv.phonemizers.enums.Phonemizer.ESPEAK` | ثابت |
| `سكريبتكونف_فونيميزيرس_ينومس_فونيميزير_يوسكافون` | `scriptconv.phonemizers.enums.Phonemizer.EUSKAPHONE` | ثابت |
| `سكريبتكونف_فونيميزيرس_يو_افتراضي_ينجين` | `scriptconv.phonemizers.eu.DEFAULT_ENGINE` | ثابت |
| `سكريبتكونف_فيرسيون_فيرسيون_ALPHA` | `scriptconv.version.VERSION_ALPHA` | ثابت |
| `سكريبتكونف_فيرسيون_فيرسيون_BUILD` | `scriptconv.version.VERSION_BUILD` | ثابت |
| `سكريبتكونف_فيرسيون_فيرسيون_MAJOR` | `scriptconv.version.VERSION_MAJOR` | ثابت |
| `سكريبتكونف_فيرسيون_فيرسيون_MINOR` | `scriptconv.version.VERSION_MINOR` | ثابت |
| `سكريبتكونف_فيرسيون_فيرسيون_STR` | `scriptconv.version.VERSION_STR` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_ARPA` | `scriptconv.notation.Notation.ARPA` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_IPA` | `scriptconv.notation.Notation.IPA` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_RFE` | `scriptconv.notation.Notation.RFE` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_ارابيك` | `scriptconv.notation.Notation.ARABIC` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_بوكوالتير` | `scriptconv.notation.Notation.BUCKWALTER` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_كسامبا` | `scriptconv.notation.Notation.XSAMPA` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_كوتوفيا` | `scriptconv.notation.Notation.COTOVIA` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_كيرشينباوم` | `scriptconv.notation.Notation.KIRSHENBAUM` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_ليكسيكوي` | `scriptconv.notation.Notation.LEXIQUE` | ثابت |
| `سكريبتكونف_نوتاتيون_نوتاتيون_مانتوق` | `scriptconv.notation.Notation.MANTOQ` | ثابت |
