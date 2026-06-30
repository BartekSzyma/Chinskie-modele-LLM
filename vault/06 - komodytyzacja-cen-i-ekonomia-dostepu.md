---
tytul: "Komodytyzacja cen i ekonomia dostępu"
sekcja_idx: 5
source_tier: primary
tematy: ["komodytyzacja-cen-i-ekonomia-dostepu"]
data_utworzenia: "2026-06-30"
---
# Komodytyzacja cen i ekonomia dostępu


Chińskie laby sprzedają dostęp do modeli klasy frontier za ułamek ceny amerykańskich liderów: flagowy DeepSeek V4 Flash kosztuje 0,14 USD za 1M tokenów wejścia przy chybieniu cache, a przy trafieniu zaledwie 0,0028 USD ([cennik DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) 🔵). Ta sekcja weryfikuje tezę o "80-90% taniej" na konkretnych parach modeli, rozkłada strukturę kosztów (MoE - architektura "mieszanki ekspertów", w której na każdy token liczy się tylko ułamek sieci; FP8 - oszczędny, 8-bitowy format obliczeń; ceny off-peak, czyli zniżki poza godzinami szczytu) i pyta, czy to realna efektywność architektury, czy subsydiowany dumping.
## W skrócie

Chińskie laby (DeepSeek, Qwen, Kimi, GLM, MiniMax) sprzedają modele klasy frontier za ułamek ceny amerykańskich liderów: DeepSeek V4 Flash kosztuje 0,14 USD za 1M tokenów wejścia i 0,28 USD za 1M wyjścia, podczas gdy GPT-5.5 OpenAI to 5,00 USD wejście i 30,00 USD wyjście - różnica rzędu 97-99 procent. Hipoteza "80-90 procent taniej" trzyma się dla par flagowiec vs flagowiec, ale topnieje przy modelach budżetowych po obu stronach (Qwen-turbo vs GPT-5.4-nano to "tylko" 75 procent taniej). Zyskują kupujący tokeny (deweloperzy, startupy) i firmy na self-hostingu open-weight; tracą frontier laby - skorygowana marża brutto OpenAI spadła z 40 do 33 procent rok do roku. Sporne pozostaje, czy niskie ceny to realna efektywność architektury (MoE, MLA, FP8), czy subsydiowany loss-leader. Tempo zmian jest dramatyczne: mediana ceny inferencji spada wg Epoch AI o 50x rocznie, a po styczniu 2024 nawet 200x.

## Ceny API: chińskie modele vs amerykańscy liderzy (USD za 1M tokenów)

Punktem odniesienia są oficjalne cenniki. Po stronie amerykańskiej (stan 2026-06-30) flagowy 🔵 [GPT-5.5 OpenAI kosztuje 5,00 USD wejście i 30,00 USD wyjście](https://platform.openai.com/docs/pricing), tańszy 🔵 [GPT-5.4 to 2,50 / 15,00 USD, a budżetowy GPT-5.4-nano 0,20 / 1,25 USD](https://platform.openai.com/docs/pricing). 🔵 [Claude Opus 4.8 Anthropic to 5,00 / 25,00 USD, Sonnet 4.6 to 3,00 / 15,00 USD, a Haiku 4.5 to 1,00 / 5,00 USD](https://www.anthropic.com/pricing). 🔵 [Gemini 2.5 Pro Google to 1,25 / 10,00 USD (do 200K tokenów kontekstu), Gemini 2.5 Flash 0,30 / 2,50 USD, a Flash-Lite 0,10 / 0,40 USD](https://ai.google.dev/gemini-api/docs/pricing); nowszy 🔵 [Gemini 3.5 Pro to 1,50 / 9,00 USD](https://ai.google.dev/gemini-api/docs/pricing).

Po stronie chińskiej rozpiętość jest ogromna, ale dolna granica leży znacznie niżej. 🔵 [DeepSeek V4 Flash to 0,14 USD wejście (cache miss) i 0,28 USD wyjście, z kontekstem 1M tokenów](https://api-docs.deepseek.com/quick_start/pricing); droższy 🔵 [DeepSeek V4 Pro w cenie promocyjnej to 0,435 / 0,87 USD](https://api-docs.deepseek.com/quick_start/pricing), a w cenie katalogowej (po promo) ok. 1,74 / 3,48 USD. Alibaba Qwen (ceny z agregatora, oficjalny cennik USD był niedostępny - strona zwróciła 404): 🟠 [qwen-turbo 0,05 / 0,20 USD, qwen-plus 0,40 / 1,20 USD, qwen-max 1,60 / 6,40 USD](https://portkey.ai/models/dashscope/qwen-turbo). Moonshot Kimi: 🟠 [Kimi K2.6 to 0,95 USD wejście i 4,00 USD wyjście, z cache'owanym wejściem 0,16 USD i oknem 262 144 tokenów](https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/), a 🟠 [starszy Kimi K2.5 to 0,60 / 3,00 USD](https://costgoat.com/pricing/kimi-api). Zhipu GLM podaje ceny w juanach: 🔵 [GLM-5.2 to 8 CNY wejście i 28 CNY wyjście za 1M tokenów, a GLM-4.7-Flash jest darmowy (免费)](https://open.bigmodel.cn/pricing); w przeliczeniu na USD agregator podaje 🟠 [GLM-5.2 od 1,00 USD wejście i 4,00 USD wyjście](https://cloudprice.net/models/zhipu-glm-5-2) oraz 🟠 [GLM-4.7 Flash 0,06 / 0,40 USD](https://llmcostcalc.com/cloud/zhipu). MiniMax (cennik oficjalny): 🔵 [MiniMax-M3 to 0,30 USD wejście i 1,20 USD wyjście (stała zniżka 50 procent dla wejść do 512K), z odczytem cache 0,06 USD](https://platform.minimax.io/docs/guides/pricing-paygo); 🔵 [MiniMax-M2.7 również 0,30 / 1,20 USD](https://platform.minimax.io/docs/guides/pricing-paygo).

Wniosek: najtańsze chińskie flagowce (DeepSeek V4 Flash, GLM-4.7 Flash) plasują się o rząd wielkości poniżej amerykańskich flagowców, a często poniżej amerykańskich modeli budżetowych klasy nano/Flash-Lite. Dla inwestora oznacza to trwałą presję na cenniki i marże amerykańskich dostawców API: punkt odniesienia "ile kosztuje token klasy frontier" wyznaczają dziś w dużej mierze laby z Chin.

## Hipoteza "80-90 procent taniej" - weryfikacja na konkretnych parach

Teza komodytyzacji mówi, że chińskie modele są o 80-90 procent tańsze. Na cennikach katalogowych wygląda to tak:

- Najmocniejszy przypadek: 🔵 [DeepSeek V4 Flash vs GPT-5.5 - to 97 procent taniej na wejściu (5,00 vs 0,14) i 99 procent taniej na wyjściu (30,00 vs 0,28)](https://api-docs.deepseek.com/quick_start/pricing). Niezależny komentator określa to jako 🟠 [roughly 35 to 100 times cheaper per token niż GPT-5.5 lub Claude Opus 4.8](https://developer.puter.com/tutorials/deepseek-api-pricing/) - czyli hipoteza jest tu wręcz PRZEKROCZONA.
- Para flagship vs flagship: 🔵 [DeepSeek V4 Pro (promo) vs GPT-5.5 - 91 procent taniej wejście (5,00 vs 0,435) i 97 procent taniej wyjście (30,00 vs 0,87)](https://api-docs.deepseek.com/quick_start/pricing); analogicznie 🔵 [DeepSeek V4 Pro vs Claude Opus 4.8 - 91 procent wejście i 96,5 procent wyjście (25,00 vs 0,87)](https://www.anthropic.com/pricing). Te pary PRZEKRACZAJĄ przedział "80-90 procent" - przy 91-97 procent taniej są jeszcze tańsze, niż zakłada hipoteza.
- GLM-5.2 (proxy USD) vs GPT-5.5: 🟠 [80 procent taniej wejście (5,00 vs 1,00) i 87 procent wyjście (30,00 vs 4,00)](https://cloudprice.net/models/zhipu-glm-5-2) - idealnie w przedziale hipotezy.
- Gdzie hipoteza NIE wychodzi: porównując modele budżetowe po obu stronach. 🟠 [Qwen-turbo vs GPT-5.4-nano - tylko 75 procent taniej wejście (0,20 vs 0,05) i 84 procent wyjście (1,25 vs 0,20)](https://portkey.ai/models/dashscope/qwen-turbo). 🟠 [Kimi K2.6 vs Claude Sonnet 4.6 - 68 procent taniej wejście (3,00 vs 0,95) i 73 procent wyjście (15,00 vs 4,00)](https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/).

Konkluzja: "80-90 procent taniej" jest PRAWDZIWE dla par flagowiec chiński vs flagowiec amerykański na cenach katalogowych, a dla najtańszych chińskich modeli nawet zaniżone. Załamuje się jednak, gdy zestawia się chiński model budżetowy z amerykańskim modelem budżetowym (nano/mini), bo Amerykanie też mają już bardzo tanie warianty. Wynik zależy więc krytycznie od doboru pary.

## Struktura kosztów: MoE, MLA, FP8, chipy i prompt caching

Argument "realnie taniej dzięki architekturze" opiera się na efektywności technicznej DeepSeek. 🔵 [DeepSeek-V3 to model Mixture-of-Experts o 671 mld parametrów całkowitych, ale tylko 37 mld aktywowanych na token](https://arxiv.org/abs/2412.19437) - to fundament niskiego kosztu inferencji, bo liczy się tylko część sieci. 🔵 [Pełny trening V3 wymagał jedynie 2,788 mln godzin GPU H800 przy 14,8 biliona tokenów treningowych](https://arxiv.org/abs/2412.19437). Drugi filar to Multi-head Latent Attention (MLA), technika oszczędzająca pamięć KV cache - bufor wcześniej przetworzonych tokenów, który rośnie wraz z długością kontekstu. 🟠 [MLA redukuje pamięć KV cache potrzebną na zapytanie o ok. 93,3 procent](https://mp.weixin.qq.com/s/wCzz-FDhUfU3MiHyNYDb6g), co bezpośrednio obniża koszt obsługi długiego kontekstu. Trzeci to precyzja: 🔵 [DeepSeek zwalidował trening w mieszanej precyzji FP8 na ekstremalnie dużym modelu jako pierwszy](https://github.com/deepseek-ai/deepseek-v3).

Sprzęt: chińskie laby działają na chipach dostosowanych do kontroli eksportowych. 🟠 [NVIDIA H800 ma przepustowość NVLink 400 GB/s - mniej niż 900 GB/s w H100](https://byecheck.com/zh-hant/d/deepseek-r1-private-deployment-gpu-selection-guide-nvidia-a100-h100-a800-h800-h20-series_2223.html); jeszcze bardziej okrojony 🟠 [H20 ma 96 GB HBM3, ale jego moc FP8 spadła do 296 TFLOPS - zaledwie 7,5 procent H100](https://www.toutiao.com/article/7581659687112819227/). Skalę zaplecza DeepSeek SemiAnalysis szacuje na 🟠 [ok. 50 tys. GPU Hopper](https://zhuanlan.zhihu.com/p/21246242885), w tym 🟠 [ok. 10 tys. H800 i 10 tys. H100, z łącznym nakładem na GPU ponad 500 mln USD](https://m.huxiu.com/article/3977878.html). Użycie chipów Huawei Ascend w produkcyjnym API DeepSeek pozostaje 🔵 [niepotwierdzone konkretnymi liczbami](https://api-docs.deepseek.com/quick_start/pricing) - wspomina się partnerstwo z Huawei, ale bez danych.

Optymalizacje inferencji widać też w cennikach przez prompt caching. 🔵 [Cache hit DeepSeek V4 Flash to 0,0028 USD za 1M - zaledwie 2 procent ceny cache miss (0,14)](https://api-docs.deepseek.com/quick_start/pricing). Dla obciążeń z powtarzalnym kontekstem (RAG, agenci, długie prompty systemowe) tak agresywny caching ścina realny koszt niemal do zera, co dodatkowo powiększa przewagę cenową chińskich dostawców. U Amerykanów 🔵 [cache'owane wejście GPT-5.5 to 0,50 USD, czyli 10 procent ceny wejścia](https://platform.openai.com/docs/pricing), a 🔵 [Claude Sonnet 4.6 ma odczyt cache 0,30 USD wobec 3,00 wejścia](https://www.anthropic.com/pricing). MiniMax oferuje 🔵 [odczyt cache 0,06 USD i zapis cache 0,375 USD dla M2.7](https://platform.minimax.io/docs/guides/pricing-paygo). Co do off-peak pricingu DeepSeek: w aktualnym cenniku V4 (stan 2026-06-30) 🔵 [brak rozróżnienia peak/off-peak](https://api-docs.deepseek.com/quick_start/pricing) - historyczne rabaty off-peak 🔵 [zakończyły się 5 września 2025 wraz z premierą V3.1](https://api-docs.deepseek.com/news/news250821), więc dawny mechanizm taniego pisania w godzinach nocnych już nie obowiązuje w starej formie.

## Open-weight jako presja na marże: self-hosting vs API

Dodatkowy wektor presji to otwarte wagi. 🔵 [Checkpointy DeepSeek-V3 są publicznie dostępne](https://arxiv.org/abs/2412.19437), 🟠 [DeepSeek-R1 jest na licencji MIT](https://www.llmreference.com/compare/deepseek-r1/deepseek-v3.1), 🟠 [wagi Kimi K2 są na Hugging Face do lokalnego wdrożenia](https://theoncetimes.com/ai/moonshot-ai-unveils-kimi-k2-an-open-agentic-intelligence-model-trained-on-155-trillion-tokens), a 🟠 [GLM-4.7 / GLM-5 to wielojęzyczny MoE z dostępnymi wagami](https://cloudprice.net/models/zhipu-glm-4-7). To pozwala dużym graczom zejść z API na własną infrastrukturę.

Kiedy self-hosting się opłaca? Ekonomia zależy od wolumenu. 🟠 [Wynajem 1x A100 80GB na Azure to ok. 88-100 USD dziennie (3,67 USD/h), a na Lambda Labs ok. 30-40 USD dziennie](https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/), podczas gdy ten sam Llama 3.3 70B przez API kosztuje ok. 🟠 [0,12 USD za 1M tokenów wejścia](https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/). Progi opłacalności rozjeżdżają się zależnie od tego, z czym porównujemy: 🟠 [wobec zamkniętych modeli frontier (GPT-4.1, Claude 4) self-hosting wychodzi na zero przy ok. 2-5 mln tokenów dziennie, ale wobec tanich dostawców API open-modeli jak Together AI próg skacze do 50M+ tokenów dziennie](https://www.sitepoint.com/self-hosted-llm-costs-2026/). Inne źródło podaje 🟠 [5-10 mln tokenów miesięcznie dla API premium (GPT-4o, Claude Sonnet) i 50-100 mln tokenów miesięcznie dla API budżetowych (DeepSeek, GPT-4o mini)](https://www.aipricingmaster.com/blog/self-hosting-ai-models-cost-vs-api). Sens: im tańsze API, tym wyżej leży próg, od którego self-hosting ma sens - paradoksalnie tanie chińskie API podkopują argument za self-hostingiem, ale jednocześnie wymuszają niskie ceny na całym rynku.

Efekt na marżach frontier labów jest realny. 🟠 [Skorygowana marża brutto OpenAI spadła do 33 procent z 40 procent rok wcześniej (dane The Information)](https://www.mbi-deepdives.com/hyperscalers/), przy 🟠 [łącznych kosztach inferencji 8,4 mld USD w 2025](https://www.klover.ai/openai_ai_frontier_profitable_indepth_analysis_2026/). Anthropic szacowany jest na 🟠 [ok. 60 procent marży brutto](https://www.tanayj.com/p/the-gross-margin-debate-in-ai), ale 🟠 [obniżył prognozę marży 2025 do 40 procent z 50 procent z powodu rosnących kosztów inferencji](https://businessengineer.ai/p/beyond-software-the-economics-of). Zarazem 🟠 [marża obliczeniowa OpenAI na płatnych użytkownikach wzrosła do ok. 70 procent w październiku 2025 z ok. 52 procent na koniec 2023](https://coincodex.com/article/78968/openai-doubles-margins-in-2025-as-ai-costs-fall-and-revenues-surge/) - obraz jest więc mieszany (rozwinięcie w Kontrowersjach).

## Reakcja cenowa USA: obniżki, modele mini, prompt caching, batch API

Amerykańscy liderzy odpowiadają agresywnymi obniżkami i tanimi wariantami. OpenAI: 🔵 [GPT-4o w sierpniu 2024 staniał z 5,00 do 2,50 USD wejście (cięcie 50 procent) i z 15,00 do 10,00 USD wyjście (cięcie 33 procent)](https://arxiv.org/html/2604.00136v2); wcześniej pojawił się 🟠 [GPT-4o-mini za 0,15 / 0,60 USD](https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025), potem 🟠 [GPT-4.1 (kwiecień 2025) za 2,00 / 8,00 USD](https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025) i 🟠 [GPT-5 (sierpień 2025) za 1,25 / 10,00 USD](https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025). Anthropic: 🟠 [Claude Opus zjechał z 15 / 75 USD (Opus 4.1, połowa 2025) do 5 / 25 USD - obniżka o 67 procent](https://suprmind.ai/hub/claude/pricing/). Google: 🟠 [Gemini 1.5 Flash spadł do 0,075 / 0,30 USD już w sierpniu 2024](https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025).

Drugie narzędzie to mechanizmy efektywnościowe. 🟠 [Batch API OpenAI daje 50 procent zniżki na wszystkich modelach](https://pecollective.com/tools/openai-api-pricing/), a prompt caching radykalnie tnie koszt powtarzalnych wejść (cache GPT-5.5 to 10 procent ceny, GPT-4.1-nano cached to 🟠 [0,025 USD](https://pecollective.com/tools/openai-api-pricing/)). Trzecie to drabinka tanich modeli jako bezpośrednia odpowiedź na chińską presję: 🔵 [GPT-5.4-mini i GPT-5.4-nano OpenAI](https://platform.openai.com/docs/pricing), 🔵 [Claude Haiku 4.5 jako "fastest, most cost-efficient"](https://www.anthropic.com/pricing) oraz 🔵 [Gemini 2.5 Flash i Flash-Lite](https://ai.google.dev/gemini-api/docs/pricing). Mimo to dolna granica chińskich cen (DeepSeek V4 Flash 0,14 / 0,28) wciąż leży poniżej amerykańskich modeli budżetowych klasy GPT-5.4-nano (0,20 / 1,25).

## Deflacja tokenów: tempo spadku "kosztu za jednostkę inteligencji"

Komodytyzacja jest częścią szerszej deflacji ceny inteligencji. 🟠 [Epoch AI (2025) szacuje medianę spadku ceny inferencji na 50x rocznie w latach 2022-2025, a dla danych po styczniu 2024 nawet 200x rocznie](https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/). a16z mówi o 🟠 [ok. 10x spadku rocznie i 1000x w trzy lata dla wydajności klasy GPT-3 (z 60 USD za 1M w listopadzie 2021 do 0,06 USD dla Llama 3.2 3B w 2024)](https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/). Dla poziomu GPT-4: 🟠 [koszt spadł z ok. 20 USD za 1M w końcu 2022 do ok. 0,40 USD w grudniu 2025 - 50x w 33 miesiące](https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets). Dla zadań klasy doktorskiej (benchmark GPQA Diamond - trudny test wiedzy eksperckiej): 🟠 [ok. 40x rocznie do początku 2024, a per-token nawet 400x rocznie dla równoważnej wydajności](https://www.agenticaipricing.com/pricing-ai-products-when-model-costs-fall-every-quarter/).

Co napędza tę deflację? Po pierwsze architektura: 🟠 [MoE odpowiada szacunkowo za 3-5x redukcji kosztu](https://www.aimagicx.com/blog/llm-pricing-collapse-developer-guide-building-cheap-ai-2026). Po drugie techniki serwowania: 🟠 [speculative decoding, continuous batching i optymalizacja KV-cache dają 2-3x](https://www.aimagicx.com/blog/llm-pricing-collapse-developer-guide-building-cheap-ai-2026), a 🟠 [kwantyzacja redukuje koszty operacyjne o dodatkowe 60-70 procent](https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets). Po trzecie sprzęt: 🟠 [architektura NVIDIA Blackwell daje ponad 1000 tokenów/s na użytkownika - 15x poprawy względem poprzedniej generacji](https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets). Chińskie modele MoE (DeepSeek, GLM, MiniMax, Qwen) siedzą dokładnie w sercu tego trendu i przyspieszają go cenowo.


## Rycina 1

**Rycina 1. Ceny API (wyjście) wybranych modeli, USD za 1M tokenów** (źródło: oprac. własne na podstawie cenników DeepSeek, OpenAI, Anthropic, Google, MiniMax, Zhipu, Moonshot, Alibaba).

```mermaid
xychart-beta
    title "Ceny API: wyjście (USD za 1M tokenów)"
    x-axis ["DeepSeek V4F", "MiniMax M3", "Qwen-plus", "Kimi K2.6", "GLM-5.2", "Gemini Pro", "Claude Opus", "GPT-5.5"]
    y-axis "USD / 1M tokenów" 0 --> 30
    bar [0.28, 1.20, 1.20, 4.00, 4.00, 10.00, 25.00, 30.00]
```

## Kontrowersje

**1. Ceny katalogowe vs realne rabaty enterprise; chińskie ceny poniżej kosztu czy realnie niższe dzięki architekturze**

Strona "to tylko ceny katalogowe": wszystkie liczby z cenników to ceny listowe, a realne kontrakty enterprise są niejawne. 🔵 [Brak publicznych tabel rabatów enterprise dla DeepSeek, Qwen, Kimi, GLM i MiniMax](https://platform.minimax.io/docs/guides/pricing-paygo); poziom "Enterprise" MiniMax wymaga kontaktu z działem sprzedaży. Po stronie amerykańskiej również: 🔵 [OpenAI Enterprise i Anthropic Enterprise to "Custom price"](https://www.anthropic.com/pricing), a 🔵 [Gemini Enterprise ma "tiered discounts based on usage"](https://ai.google.dev/gemini-api/docs/pricing). Oznacza to, że publiczna różnica 80-90 procent niekoniecznie utrzymuje się po negocjacjach wolumenowych po obu stronach - ale danych, które by to rozstrzygnęły, po prostu nie ma.

Strona "realnie niższe koszty" (Stanowisko A): chiński koszt wynika z architektury. 🟠 [Redukcja KV cache o 93,3 procent dzięki MLA](https://mp.weixin.qq.com/s/wCzz-FDhUfU3MiHyNYDb6g), 🔵 [trening w FP8](https://github.com/deepseek-ai/deepseek-v3) i 🟠 [koszt pełnego oficjalnego runu treningowego V3 ok. 5,576 mln USD GPU - 1/10 do 1/30 kosztu modeli tej samej skali](https://wiki.hugogu.cn/zh/ai/papers/deepseek-v3) (sam pre-trening to ok. 5,3 mln USD osobno, wg notatki 04) mają dowodzić, że niskie ceny są ekonomicznie uzasadnione. Najmocniejszy dowód strony A to własne dane produkcyjne DeepSeek z marca 2025: przy 🔵 [średnio 226,75 (szczytowo 278) węzłach H800 dzienny koszt inferencji V3/R1 wyniósł 87 072 USD](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md), a 🔵 [gdyby cały ruch rozliczyć po cenniku R1, teoretyczny przychód sięgnąłby 562 027 USD dziennie, co daje 545 procent teoretycznej marży kosztowo-zyskowej](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md). Efektywność widać w przepustowości: 🔵 [około 73,7 tys. tokenów/s prefill i 14,8 tys. tokenów/s decode na węzeł H800](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) przy 🔵 [56,3 procent tokenów wejścia trafiających do dyskowego KV cache](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) - marginalny koszt obsługi tokena jest więc realnie niski, a nie tylko deklarowany.

Strona "subsydiowany loss-leader" (Stanowisko B): kontrargument odwołuje się do pełnej skali infrastruktury, a nie do kosztu marginalnego. SemiAnalysis szacuje 🟠 [całkowity CapEx serwerów DeepSeek na ok. 1,6 mld USD](https://semianalysis.com/2025/01/31/deepseek-debates) oraz 🟠 [roczny koszt operacyjny klastrów na 944 mln USD](https://semianalysis.com/2025/01/31/deepseek-debates) i na tej podstawie twierdzi, że 🟠 [DeepSeek oferuje inferencję po cenie kosztu, by zdobyć udział w rynku, i faktycznie na tym nie zarabia](https://semianalysis.com/2025/01/31/deepseek-debates), finansując to z zasobów funduszu-matki High-Flyer. Teoretyczna marża 545 procent liczy bowiem tylko wynajem GPU obsługujących bieżący ruch, pomijając amortyzację treningu, badań i bezczynnej floty. Rozstrzygnięcia brak: 🔵 [DeepSeek nie publikuje kosztu inferencji per 1M tokenów ani pełnego rachunku zysków](https://api-docs.deepseek.com/quick_start/pricing), a 🟠 [czy realnie zarabia na inferencji, pozostaje nieujawnione](https://semianalysis.com/2025/01/31/deepseek-debates) - publicznego, niezależnego audytu kosztu inferencji po prostu nie ma. Obie strony opierają się na tych samych faktach technicznych, różnie interpretowanych.

**2. Czy "80-90 procent taniej" utrzymuje się przy production workloads (latency, throughput)**

Strona "oszczędność realna": cennik mówi sam za siebie, a publicznie znany jest limit współbieżności (concurrency) wystarczający do produkcji - 🔵 [DeepSeek V4 Flash ma concurrency limit 2500, a V4 Pro 500](https://api-docs.deepseek.com/quick_start/pricing), a zmierzona prędkość generowania starszego Moonshot V1 8k to 🟠 [200 tokenów/s](https://model.aibase.com/llm/details/1924381466142228481). Przy 🟠 [pakiecie 10 USD Kimi K2.7 Code daje 50 równoległych żądań przy 200 RPM](https://www.zidooka.com/archives/4536) - to realna przepustowość dla produkcji.

Strona "oszczędność obciążona ryzykiem": brak gwarancji jakości usługi. 🔵 [DeepSeek nie publikuje SLA latency, a w cenniku jest tylko concurrency limit, bez RPM/TPM](https://api-docs.deepseek.com/quick_start/pricing); 🔵 [rate limits Qwen DashScope i Kimi K2.6 również niedostępne publicznie](https://platform.moonshot.ai/docs/pricing/overview). Niższy limit równoległości V4 Pro (500 vs 2500 u Flash) i brak SLA sugerują, że deklarowane oszczędności mogą być okupione wyższym tail latency lub ograniczeniami throughput, a profil kosztu zależy od typu obciążenia (output-heavy coding kosztuje inaczej niż input-heavy RAG). Dla porównania jakościowego: 🟠 [średni czas odpowiedzi o3 OpenAI to 18 sekund](https://www.aifreeapi.com/en/posts/openai-o3-pricing) - czyli także drogie modele frontier nie są błyskawiczne. Twardych, porównywalnych danych production-grade dla chińskich modeli brak, więc kontrowersja pozostaje nierozstrzygnięta empirycznie.

**3. Czy marże frontier labów faktycznie spadają**

Strona "marże spadają": 🟠 [skorygowana marża brutto OpenAI spadła z 40 procent (2024) do 33 procent (2025)](https://www.mbi-deepdives.com/hyperscalers/), 🟠 [koszty inferencji sięgnęły 8,4 mld USD w 2025](https://www.klover.ai/openai_ai_frontier_profitable_indepth_analysis_2026/), a 🟠 [Anthropic obniżył prognozę marży 2025 do 40 z 50 procent przez rosnące koszty inferencji](https://businessengineer.ai/p/beyond-software-the-economics-of).

Strona "marże rosną dla płatnych użytkowników": 🟠 [marża obliczeniowa OpenAI na płatnych produktach wzrosła do ok. 70 procent w październiku 2025 z ok. 52 procent na koniec 2023](https://coincodex.com/article/78968/openai-doubles-margins-in-2025-as-ai-costs-fall-and-revenues-surge/), a 🟠 [Anthropic szacowany jest wciąż na ok. 60 procent marży brutto](https://www.tanayj.com/p/the-gross-margin-debate-in-ai). Obraz jest mieszany: marże AGREGOWANE (z darmowym tierem) spadają, ale marże na płatnych użytkownikach/API mogą rosnąć dzięki optymalizacjom. Chińska presja cenowa jest jednym z czynników, ale nie jedynym - skala darmowego ruchu i koszt treningu nowych modeli ważą równie mocno.

## Źródła

- 🔵 [api-docs.deepseek.com/pricing](https://api-docs.deepseek.com/quick_start/pricing) - oficjalny cennik DeepSeek V4 Flash/Pro, cache, concurrency (primary).
- 🔵 [api-docs.deepseek.com/news250821](https://api-docs.deepseek.com/news250821) - data zakończenia off-peak discounts (primary).
- 🔵 [platform.openai.com/docs/pricing](https://platform.openai.com/docs/pricing) - oficjalny cennik GPT-5.5/5.4/nano, cache (primary).
- 🔵 [anthropic.com/pricing](https://www.anthropic.com/pricing) - oficjalny cennik Claude Opus/Sonnet/Haiku/Fable, cache, Enterprise (primary).
- 🔵 [ai.google.dev/gemini-api/docs/pricing](https://ai.google.dev/gemini-api/docs/pricing) - oficjalny cennik Gemini 2.5/3.5 (primary).
- 🔵 [platform.minimax.io/docs/guides/pricing-paygo](https://platform.minimax.io/docs/guides/pricing-paygo) - oficjalny cennik MiniMax M3/M2.7, cache (primary).
- 🔵 [open.bigmodel.cn/pricing](https://open.bigmodel.cn/pricing) - oficjalny cennik GLM w CNY (primary).
- 🔵 [arxiv.org/abs/2412.19437](https://arxiv.org/abs/2412.19437) - DeepSeek-V3 Technical Report: parametry, godziny GPU, open-weight (primary).
- 🔵 [github.com/deepseek-ai/deepseek-v3](https://github.com/deepseek-ai/deepseek-v3) - walidacja treningu FP8 (primary).
- 🔵 [arxiv.org/html/2604.00136v2](https://arxiv.org/html/2604.00136v2) - cytat o obniżce GPT-4o sierpień 2024 (primary, cytat).
- 🟠 [portkey.ai/models/dashscope/qwen-turbo](https://portkey.ai/models/dashscope/qwen-turbo) - ceny Qwen turbo/plus/max (secondary, agregator).
- 🟠 [futureagi.com - Kimi K2.6](https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/) - ceny i okno Kimi K2.6 (secondary).
- 🟠 [costgoat.com/pricing/kimi-api](https://costgoat.com/pricing/kimi-api) - ceny Kimi K2.5 (secondary).
- 🟠 [cloudprice.net - GLM-5.2](https://cloudprice.net/models/zhipu-glm-5-2) - proxy USD GLM-5.2 (secondary).
- 🟠 [llmcostcalc.com/cloud/zhipu](https://llmcostcalc.com/cloud/zhipu) - GLM-4.7 Flash USD (secondary).
- 🟠 [developer.puter.com - DeepSeek pricing](https://developer.puter.com/tutorials/deepseek-api-pricing/) - "35-100x cheaper" (secondary).
- 🟠 [mp.weixin.qq.com - SemiAnalysis](https://mp.weixin.qq.com/s/wCzz-FDhUfU3MiHyNYDb6g) - MLA 93,3 procent, teza loss-leader (secondary).
- 🟠 [wiki.hugogu.cn - DeepSeek V3](https://wiki.hugogu.cn/zh/ai/papers/deepseek-v3) - koszt treningu 5,576 mln USD, 1/10-1/30 (secondary).
- 🟠 [byecheck.com - GPU guide](https://byecheck.com/zh-hant/d/deepseek-r1-private-deployment-gpu-selection-guide-nvidia-a100-h100-a800-h800-h20-series_2223.html) - parametry H800/H100/H20 (secondary).
- 🟠 [toutiao.com - H20 FP8](https://www.toutiao.com/article/7581659687112819227/) - FP8 H20 296 TFLOPS (secondary).
- 🟠 [m.huxiu.com - SemiAnalysis](https://m.huxiu.com/article/3977878.html) - liczba GPU i nakład DeepSeek (secondary).
- 🟠 [zhuanlan.zhihu.com](https://zhuanlan.zhihu.com/p/21246242885) - ~50 tys. GPU Hopper (secondary).
- 🟠 [detectx.com.au - self-hosting](https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/) - koszt A100, próg self-host (secondary).
- 🟠 [sitepoint.com - self-hosted costs](https://www.sitepoint.com/self-hosted-llm-costs-2026/) - break-even self-host (secondary).
- 🟠 [aipricingmaster.com - self-hosting](https://www.aipricingmaster.com/blog/self-hosting-ai-models-cost-vs-api) - break-even premium vs budget API (secondary).
- 🟠 [mbi-deepdives.com/hyperscalers](https://www.mbi-deepdives.com/hyperscalers/) - marża brutto OpenAI 33/40 procent (secondary).
- 🟠 [klover.ai - OpenAI analiza](https://www.klover.ai/openai_ai_frontier_profitable_indepth_analysis_2026/) - koszty inferencji 8,4 mld USD (secondary).
- 🟠 [coincodex.com - OpenAI margins](https://coincodex.com/article/78968/openai-doubles-margins-in-2025-as-ai-costs-fall-and-revenues-surge/) - compute margin 70/52 procent (secondary).
- 🟠 [tanayj.com - gross margin debate](https://www.tanayj.com/p/the-gross-margin-debate-in-ai) - marża Anthropic ~60 procent (secondary).
- 🟠 [businessengineer.ai](https://businessengineer.ai/p/beyond-software-the-economics-of) - prognoza marży Anthropic 40/50 procent (secondary).
- 🟠 [suprmind.ai - Claude pricing](https://suprmind.ai/hub/claude/pricing/) - obniżka Opus 67 procent (secondary).
- 🟠 [tryfusion.ai - model choice](https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025) - historia cen GPT/Gemini (secondary).
- 🟠 [pecollective.com - OpenAI pricing](https://pecollective.com/tools/openai-api-pricing/) - Batch API 50 procent, cache nano (secondary).
- 🟠 [labo-llm.fr - inference costs](https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/) - deflacja Epoch AI/a16z (secondary).
- 🟠 [redrob.io - Jevons paradox](https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets) - GPT-4-level 50x, kwantyzacja, Blackwell (secondary).
- 🟠 [agenticaipricing.com](https://www.agenticaipricing.com/pricing-ai-products-when-model-costs-fall-every-quarter/) - GPQA Diamond 40x/400x (secondary).
- 🟠 [aimagicx.com - pricing collapse](https://www.aimagicx.com/blog/llm-pricing-collapse-developer-guide-building-cheap-ai-2026) - MoE 3-5x, optymalizacje 2-3x (secondary).
- 🟠 [model.aibase.com - Moonshot](https://model.aibase.com/llm/details/1924381466142228481) - 200 tokenów/s (secondary).
- 🟠 [zidooka.com - Kimi K2.7](https://www.zidooka.com/archives/4536) - 50 concurrent przy 10 USD (secondary).
- 🟠 [aifreeapi.com - o3 pricing](https://www.aifreeapi.com/en/posts/openai-o3-pricing) - 18 s czas odpowiedzi o3 (secondary).
- 🟠 [theoncetimes.com - Kimi K2](https://theoncetimes.com/ai/moonshot-ai-unveils-kimi-k2-an-open-agentic-intelligence-model-trained-on-155-trillion-tokens) - wagi Kimi na Hugging Face (secondary).
- 🟠 [llmreference.com - DeepSeek R1](https://www.llmreference.com/compare/deepseek-r1/deepseek-v3.1) - licencja MIT (secondary).

## Dane źródłowe

- `0,14 USD/1M wejście DeepSeek V4 Flash (cache miss)` | https://api-docs.deepseek.com/quick_start/pricing | primary | "1M INPUT TOKENS (CACHE MISS) $0.14"
- `0,0028 USD/1M wejście DeepSeek V4 Flash (cache hit)` | https://api-docs.deepseek.com/quick_start/pricing | primary | "1M INPUT TOKENS (CACHE HIT) $0.0028"
- `0,28 USD/1M wyjście DeepSeek V4 Flash` | https://api-docs.deepseek.com/quick_start/pricing | primary | "1M OUTPUT TOKENS $0.28"
- `0,435 USD/1M wejście DeepSeek V4 Pro (promo)` | https://api-docs.deepseek.com/quick_start/pricing | primary | "1M INPUT TOKENS (CACHE MISS) $0.435"
- `0,87 USD/1M wyjście DeepSeek V4 Pro (promo)` | https://api-docs.deepseek.com/quick_start/pricing | primary | "1M OUTPUT TOKENS $0.87"
- `1M tokenów kontekst DeepSeek V4` | https://api-docs.deepseek.com/quick_start/pricing | primary | "CONTEXT LENGTH 1M"
- `2500 concurrency limit DeepSeek V4 Flash` | https://api-docs.deepseek.com/quick_start/pricing | primary | "Concurrency Limit 2500"
- `500 concurrency limit DeepSeek V4 Pro` | https://api-docs.deepseek.com/quick_start/pricing | primary | "Concurrency Limit 500"
- `0,55 / 2,19 USD/1M DeepSeek-R1` | https://deepseek.ai/pricing | secondary | "DeepSeek-R1: $0.55 in / $2.19 out per 1M tokens"
- `0,05 / 0,20 USD/1M Qwen-turbo` | https://portkey.ai/models/dashscope/qwen-turbo | secondary | "Per 1M tokens Input $0.05 Output $0.20"
- `0,40 / 1,20 USD/1M Qwen-plus` | https://portkey.ai/models/dashscope/qwen-plus | secondary | "Per 1M tokens Input $0.40 Output $1.20"
- `1,60 / 6,40 USD/1M Qwen-max` | https://portkey.ai/models/dashscope/qwen-max-latest | secondary | "Per 1M tokens Input $1.60 Output $6.40"
- `0,95 / 4,00 USD/1M Kimi K2.6` | https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/ | secondary | "Input is priced at $0.950 per 1M tokens and output at $4.00 per 1M tokens"
- `0,16 USD/1M cached input Kimi K2.6` | https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/ | secondary | "Cached input $0.160/M"
- `262 144 tokenów okno Kimi K2.6` | https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/ | secondary | "Context window 262,144 tokens"
- `0,60 / 3,00 USD/1M Kimi K2.5` | https://costgoat.com/pricing/kimi-api | secondary | "Kimi K2.5 ... In: $0.60 Out: $3.00"
- `8 / 28 CNY/1M GLM-5.2` | https://open.bigmodel.cn/pricing | primary | "GLM-5.2 1M 8元 28元"
- `0 CNY GLM-4.7-Flash (darmowy)` | https://open.bigmodel.cn/pricing | primary | "GLM-4.7-Flash 200K 免费 免费"
- `1,00 / 4,00 USD/1M GLM-5.2 (proxy)` | https://cloudprice.net/models/zhipu-glm-5-2 | secondary | "GLM-5.2 ... starting at $1.00/ 1M input and $4.00/ 1M output"
- `0,06 / 0,40 USD/1M GLM-4.7 Flash` | https://llmcostcalc.com/cloud/zhipu | secondary | "GLM-4.7 Flash ... $0.06/$0.4"
- `0,30 / 1,20 USD/1M MiniMax-M3` | https://platform.minimax.io/docs/guides/pricing-paygo | primary | "MiniMax-M3 ... Permanent 50% off $0.30 / M tokens ... $1.20 / M tokens"
- `0,06 USD/1M odczyt cache MiniMax-M3` | https://platform.minimax.io/docs/guides/pricing-paygo | primary | "MiniMax-M3 ... Prompt caching Read $0.06 / M tokens"
- `0,375 USD/1M zapis cache MiniMax-M2.7` | https://platform.minimax.io/docs/guides/pricing-paygo | primary | "MiniMax-M2.7 ... Prompt caching Write $0.375 / M tokens"
- `5,00 / 30,00 USD/1M GPT-5.5` | https://platform.openai.com/docs/pricing | primary | "gpt-5.5 ... Input $5.00 ... Output $30.00"
- `0,50 USD/1M cached input GPT-5.5` | https://platform.openai.com/docs/pricing | primary | "gpt-5.5 ... Cached input $0.50"
- `2,50 / 15,00 USD/1M GPT-5.4` | https://platform.openai.com/docs/pricing | primary | "gpt-5.4 ... Input $2.50 ... Output $15.00"
- `0,20 / 1,25 USD/1M GPT-5.4-nano` | https://platform.openai.com/docs/pricing | primary | "gpt-5.4-nano ... Input $0.20 ... Output $1.25"
- `5,00 / 25,00 USD/1M Claude Opus 4.8` | https://www.anthropic.com/pricing | primary | "Opus 4.8 Input $5 / MTok Output $25 / MTok"
- `0,50 USD/1M cached input Claude Opus 4.8` | https://www.anthropic.com/pricing | primary | "Prompt caching Read $0.50 / MTok"
- `3,00 / 15,00 USD/1M Claude Sonnet 4.6` | https://www.anthropic.com/pricing | primary | "Sonnet 4.6 Input $3 / MTok Output $15 / MTok"
- `0,30 USD/1M odczyt cache Claude Sonnet 4.6` | https://www.anthropic.com/pricing | primary | "Sonnet 4.6 ... Prompt caching Read $0.30 / MTok"
- `1,00 / 5,00 USD/1M Claude Haiku 4.5` | https://www.anthropic.com/pricing | primary | "Haiku 4.5 Input $1 / MTok Output $5 / MTok"
- `1,25 / 10,00 USD/1M Gemini 2.5 Pro (≤200K)` | https://ai.google.dev/gemini-api/docs/pricing | primary | "Input price $1.25: prompt <= 200K tokens ... Output price $10.00"
- `0,30 / 2,50 USD/1M Gemini 2.5 Flash` | https://ai.google.dev/gemini-api/docs/pricing | primary | "Gemini 2.5 Flash ... Input price $0.30 ... Output price $2.50"
- `0,10 / 0,40 USD/1M Gemini 2.5 Flash-Lite` | https://ai.google.dev/gemini-api/docs/pricing | primary | "Input price (text/image/video) $0.10 ... Output price $0.40"
- `1,50 / 9,00 USD/1M Gemini 3.5 Pro` | https://ai.google.dev/gemini-api/docs/pricing | primary | "Gemini 3.5 Pro ... Input price $1.50 ... Output price $9.00"
- `97 procent taniej wejście DeepSeek V4 Flash vs GPT-5.5` | https://api-docs.deepseek.com/quick_start/pricing | primary | "(5.00 - 0.14)/5.00 = 97.2%"
- `99 procent taniej wyjście DeepSeek V4 Flash vs GPT-5.5` | https://platform.openai.com/docs/pricing | primary | "(30.00 - 0.28)/30.00 = 99.1%"
- `35-100x taniej DeepSeek V4 Flash vs GPT-5.5/Opus 4.8` | https://developer.puter.com/tutorials/deepseek-api-pricing/ | secondary | "roughly 35 to 100 times cheaper per token than GPT-5.5 or Claude Opus 4.8"
- `91 procent taniej wejście DeepSeek V4 Pro vs GPT-5.5` | https://api-docs.deepseek.com/quick_start/pricing | primary | "(5.00 - 0.435)/5.00 = 91.3%"
- `96,5 procent taniej wyjście DeepSeek V4 Pro vs Claude Opus 4.8` | https://www.anthropic.com/pricing | primary | "(25.00 - 0.87)/25.00 = 96.5%"
- `75 procent taniej wejście Qwen-turbo vs GPT-5.4-nano` | https://portkey.ai/models/dashscope/qwen-turbo | secondary | "(0.20 - 0.05)/0.20 = 75%"
- `68 procent taniej wejście Kimi K2.6 vs Claude Sonnet 4.6` | https://futureagi.com/llm-cost-calculator/moonshot/kimi-k2-6/ | secondary | "(3.00 - 0.95)/3.00 = 68.3%"
- `80 procent taniej wejście GLM-5.2 vs GPT-5.5 (proxy)` | https://cloudprice.net/models/zhipu-glm-5-2 | secondary | "(5.00 - 1.00)/5.00 = 80%"
- `671 mld parametrów całkowitych DeepSeek-V3` | https://arxiv.org/abs/2412.19437 | primary | "671B total parameters with 37B activated for each token"
- `37 mld aktywowanych parametrów/token DeepSeek-V3` | https://arxiv.org/abs/2412.19437 | primary | "37B activated for each token"
- `2,788 mln godzin H800 GPU trening V3` | https://arxiv.org/abs/2412.19437 | primary | "DeepSeek-V3 requires only 2.788M H800 GPU hours for its full training"
- `14,8 biliona tokenów treningowych V3` | https://arxiv.org/abs/2412.19437 | primary | "We pre-train DeepSeek-V3 on 14.8 trillion diverse and high-quality tokens"
- `93,3 procent redukcji KV cache przez MLA` | https://mp.weixin.qq.com/s/wCzz-FDhUfU3MiHyNYDb6g | secondary | "将每次查询所需的KV缓存减少了约93.3%"
- `FP8 framework treningu DeepSeek-V3` | https://github.com/deepseek-ai/deepseek-v3 | primary | "We design an FP8 mixed precision training framework"
- `400 GB/s NVLink H800` | https://byecheck.com/zh-hant/d/deepseek-r1-private-deployment-gpu-selection-guide-nvidia-a100-h100-a800-h800-h20-series_2223.html | secondary | "NVIDIA H800 80GB ... NVLink bandwidth 400 GB/s"
- `900 GB/s NVLink H100` | https://byecheck.com/zh-hant/d/deepseek-r1-private-deployment-gpu-selection-guide-nvidia-a100-h100-a800-h800-h20-series_2223.html | secondary | "NVIDIA H100 ... NVLink bandwidth 900 GB/s"
- `96 GB HBM3 H20` | https://byecheck.com/zh-hant/d/deepseek-r1-private-deployment-gpu-selection-guide-nvidia-a100-h100-a800-h800-h20-series_2223.html | secondary | "NVIDIA H20 ... Memory 96GB HBM3"
- `296 TFLOPS FP8 H20 (7,5 procent H100)` | https://www.toutiao.com/article/7581659687112819227/ | secondary | "FP8算力降至296 TFLOPS（仅为H100的7.5%）"
- `~50 tys. GPU Hopper DeepSeek` | https://zhuanlan.zhihu.com/p/21246242885 | secondary | "推测DeepSeek大约有5万Hopper GPU"
- `~10 tys. H800 + 10 tys. H100, nakład >500 mln USD` | https://m.huxiu.com/article/3977878.html | secondary | "我们认为深度求索拥有约10000个H800和10000个H100 ... 在GPU上的投资也超过5亿美元"
- `Ascend w API DeepSeek - niepotwierdzone` | https://api-docs.deepseek.com/quick_start/pricing | primary | "Brak oficjalnego potwierdzenia użycia Ascend w publicznym API DeepSeek"
- `off-peak discounts zakończone 2025-09-05` | https://api-docs.deepseek.com/news/news250821 | primary | "off-peak discounts end at Sep 5th, 2025, 16:00 (UTC Time)"
- `0,12 USD/1M Llama 3.3 70B przez API` | https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/ | secondary | "Llama 3.3 (70B) - ~$0.12 per million prompt tokens"
- `88-100 USD/dzień A100 80GB Azure` | https://www.detectx.com.au/cost-comparison-api-vs-self-hosting-for-open-weight-llms/ | secondary | "An NVIDIA A100 80GB on Azure is about $3.67/hour ... ~$88 per 24-hour day per GPU"
- `2-5 mln tokenów/dzień break-even vs frontier` | https://www.sitepoint.com/self-hosted-llm-costs-2026/ | secondary | "self-hosting on a reserved cloud GPU breaks even at roughly 2M to 5M tokens per day"
- `50M+ tokenów/dzień break-even vs Together AI` | https://www.sitepoint.com/self-hosted-llm-costs-2026/ | secondary | "the break-even shifts dramatically higher, often to 50M+ tokens per day"
- `5-10 mln tokenów/mies. break-even premium API` | https://www.aipricingmaster.com/blog/self-hosting-ai-models-cost-vs-api | secondary | "For premium APIs (GPT-4o, Claude Sonnet), break-even typically occurs at 5-10 million tokens monthly"
- `50-100 mln tokenów/mies. break-even budget API` | https://www.aipricingmaster.com/blog/self-hosting-ai-models-cost-vs-api | secondary | "For budget APIs (DeepSeek, GPT-4o mini), you need 50-100 million tokens monthly"
- `33 procent skorygowana marża brutto OpenAI 2025` | https://www.mbi-deepdives.com/hyperscalers/ | secondary | "adjusted gross margin ... fell to 33% from 40% the year prior"
- `40 procent skorygowana marża brutto OpenAI 2024` | https://www.mbi-deepdives.com/hyperscalers/ | secondary | "fell to 33% from 40% the year prior"
- `8,4 mld USD kosztów inferencji OpenAI 2025` | https://www.klover.ai/openai_ai_frontier_profitable_indepth_analysis_2026/ | secondary | "In 2025, total inference costs reached $8.4 billion"
- `70 procent compute margin OpenAI płatni (X 2025)` | https://coincodex.com/article/78968/openai-doubles-margins-in-2025-as-ai-costs-fall-and-revenues-surge/ | secondary | "raising compute margins to about 70% in October"
- `52 procent compute margin OpenAI koniec 2023` | https://coincodex.com/article/78968/openai-doubles-margins-in-2025-as-ai-costs-fall-and-revenues-surge/ | secondary | "compute margins of around 52% at the end of 2023"
- `60 procent gross margin Anthropic (szacunek)` | https://www.tanayj.com/p/the-gross-margin-debate-in-ai | secondary | "Anthropic's numbers per the Information also hover around 60%"
- `40 procent prognoza marży Anthropic 2025 (z 50)` | https://businessengineer.ai/p/beyond-software-the-economics-of | secondary | "Anthropic lowered its 2025 gross margin forecast to 40% from 50%"
- `GPT-4o 5,00->2,50 wejście (cięcie 50 procent) VIII 2024` | https://arxiv.org/html/2604.00136v2 | primary | "gpt-4o-2024-08-06 at $2.50 per million input tokens, down from $5.00 (50% cut)"
- `GPT-4o 15,00->10,00 wyjście (cięcie 33 procent)` | https://arxiv.org/html/2604.00136v2 | primary | "output at $10.00, down from $15.00 (33% cut)"
- `0,15 / 0,60 USD/1M GPT-4o-mini` | https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025 | secondary | "GPT-4o Mini is $0.15 in and $0.60 out"
- `2,00 / 8,00 USD/1M GPT-4.1 (IV 2025)` | https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025 | secondary | "Pricing is lower than 4o: $2.00 per 1M input and $8.00 per 1M output"
- `1,25 / 10,00 USD/1M GPT-5 (VIII 2025)` | https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025 | secondary | "GPT-5 API pricing is $1.25 per 1M input and $10 per 1M output"
- `0,025 USD/1M cached input GPT-4.1-nano` | https://pecollective.com/tools/openai-api-pricing/ | secondary | "GPT-4.1 Nano ... Cached $0.025"
- `50 procent zniżki Batch API OpenAI` | https://pecollective.com/tools/openai-api-pricing/ | secondary | "Batch API discount confirmed at 50% across all models"
- `Claude Opus 15/75 -> 5/25 (obniżka 67 procent)` | https://suprmind.ai/hub/claude/pricing/ | secondary | "dropped from $15/$75 ... to $5/$25 ... 67% reduction from Opus 4.1's $15/$75"
- `0,075 / 0,30 USD/1M Gemini 1.5 Flash (VIII 2024)` | https://tryfusion.ai/blog/how-to-choose-the-best-ai-model-for-your-company-in-mid-2025 | secondary | "Gemini 1.5 Flash fell to $0.075 in / $0.30 out in Aug 2024"
- `50x spadek roczny mediany inferencji (2022-2025)` | https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/ | secondary | "Median decline: 50x per year over 2022-2025 data"
- `200x spadek roczny po styczniu 2024` | https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/ | secondary | "Post-January 2024 data only: 200x per year"
- `1000x spadek w 3 lata dla GPT-3-level (a16z)` | https://labo-llm.fr/en/infrastructure/inference-vs-training-costs/ | secondary | "GPT-3 -> $60 per million tokens ... Llama 3.2 3B -> $0.06 ... 1,000 times in three years"
- `20 -> 0,40 USD/1M GPT-4-level (50x w 33 mies.)` | https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets | secondary | "late 2022 ... roughly $20 per million tokens ... By December 2025 ... approximately $0.40 ... a 50x decline in 33 months"
- `40x/400x roczny spadek GPQA Diamond` | https://www.agenticaipricing.com/pricing-ai-products-when-model-costs-fall-every-quarter/ | secondary | "decreased at approximately 40x per year ... Per-token pricing ... 400x annually"
- `3-5x redukcja kosztu dzięki MoE` | https://www.aimagicx.com/blog/llm-pricing-collapse-developer-guide-building-cheap-ai-2026 | secondary | "MoE ... accounts for an estimated 3-5x cost reduction"
- `2-3x redukcja przez speculative decoding/batching/KV-cache` | https://www.aimagicx.com/blog/llm-pricing-collapse-developer-guide-building-cheap-ai-2026 | secondary | "reduced the computational cost of serving a given model by 2-3x"
- `60-70 procent redukcja kosztów przez kwantyzację` | https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets | secondary | "quantization techniques are reducing operational costs by an additional 60-70%"
- `15x poprawa throughput NVIDIA Blackwell` | https://redrob.io/blog/the-jevons-paradox-of-ai-why-cheaper-intelligence-creates-bigger-markets | secondary | "over 1,000 tokens per second per user, a 15x improvement"
- `5,576 mln USD koszt pełnego runu treningowego V3 (1/10-1/30)` | https://wiki.hugogu.cn/zh/ai/papers/deepseek-v3 | secondary | "557.6 万美元 ... 仅为同等规模模型的 1/10 到 1/30"
- `DeepSeek sprzedaje inferencję po koszcie (teza)` | https://mp.weixin.qq.com/s/wCzz-FDhUfU3MiHyNYDb6g | secondary | "DeepSeek 以成本价提供推理是为了获得市场份额，而实际上并没有赚到钱"
- `Enterprise OpenAI/Anthropic - "Custom price"` | https://www.anthropic.com/pricing | primary | "Enterprise ... Custom price"
- `Gemini Enterprise - tiered discounts` | https://ai.google.dev/gemini-api/docs/pricing | primary | "Enterprise ... Tiered discounts (based on usage)"
- `200 tokenów/s Moonshot V1 8k` | https://model.aibase.com/llm/details/1924381466142228481 | secondary | "actual measured generation speed is 200 tokens/s"
- `50 concurrent / 200 RPM przy 10 USD Kimi K2.7 Code` | https://www.zidooka.com/archives/4536 | secondary | "at $10 cumulative recharge, you get 50 concurrent requests at 200 RPM"
- `18 s średni czas odpowiedzi o3` | https://www.aifreeapi.com/en/posts/openai-o3-pricing | secondary | "o3's average 18-second response time"
- `DeepSeek-V3 open-weight checkpointy dostępne` | https://arxiv.org/abs/2412.19437 | primary | "The model checkpoints are available at this https URL"
- `Licencja MIT DeepSeek-R1` | https://www.llmreference.com/compare/deepseek-r1/deepseek-v3.1 | secondary | "License MIT OSI-approved"
- `Wagi Kimi K2 na Hugging Face` | https://theoncetimes.com/ai/moonshot-ai-unveils-kimi-k2-an-open-agentic-intelligence-model-trained-on-155-trillion-tokens | secondary | "Developers can also access the model's weights on Hugging Face for local deployment"
- `226,75 średnio / 278 szczyt węzłów H800 inferencja V3/R1` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "the combined peak node occupancy for V3 and R1 inference services reached 278 ... with an average occupancy of 226.75 nodes"
- `87 072 USD/dzień koszt operacyjny inferencji DeepSeek V3/R1` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "Assuming the leasing cost of one H800 GPU is $2 per hour, the total daily cost amounts to $87,072"
- `545 procent teoretyczna marża kosztowo-zyskowa (przychód 562 027 USD/dzień)` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "If all tokens were billed at DeepSeek-R1's pricing, the total daily revenue would be $562,027, with a cost profit margin of 545%"
- `73,7k tokenów/s prefill na węzeł H800` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "Each H800 node delivers an average throughput of ~73.7k tokens/s input (including cache hits) during prefilling"
- `14,8k tokenów/s decode na węzeł H800` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "or ~14.8k tokens/s output during decoding"
- `56,3 procent trafień do dyskowego KV cache` | https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md | primary | "Total input tokens: 608B, of which 342B tokens (56.3%) hit the on-disk KV cache"
- `~1,6 mld USD całkowity CapEx serwerów DeepSeek (SemiAnalysis)` | https://semianalysis.com/2025/01/31/deepseek-debates | secondary | "the total server CapEx for DeepSeek is ~$1.6B"
- `944 mln USD roczny koszt operacyjny klastrów DeepSeek (SemiAnalysis)` | https://semianalysis.com/2025/01/31/deepseek-debates | secondary | "a considerable cost of $944M associated with operating such clusters"
- `DeepSeek "inference at cost" - czy zarabia: nieujawnione (SemiAnalysis)` | https://semianalysis.com/2025/01/31/deepseek-debates | secondary | "we think DeepSeek is providing inference at cost to gain market share, and not actually making any money"


