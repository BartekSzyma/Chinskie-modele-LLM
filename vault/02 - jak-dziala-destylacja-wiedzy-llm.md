---
tytul: "Jak działa destylacja wiedzy LLM"
sekcja_idx: 1
source_tier: primary
tematy: ["jak-dziala-destylacja-wiedzy-llm"]
data_utworzenia: "2026-06-30"
---
# Jak działa destylacja wiedzy LLM


Destylacja wiedzy to technika przenoszenia kompetencji z dużego, drogiego modelu-nauczyciela do mniejszego, taniego modelu-ucznia. Pojęcie wprowadzili w 2015 r. Geoffrey Hinton, Oriol Vinyals i Jeff Dean ([arXiv:1503.02531](https://arxiv.org/abs/1503.02531) 🔵), ale wobec zamkniętych API stosuje się dziś głównie jej wariant sekwencyjny (synteza par pytanie-odpowiedź), a nie klasyczną destylację na logitach. Ta sekcja wyjaśnia mechanizmy, taksonomię i precedensy oraz pokazuje, że laby amerykańskie również destylują.
## W skrócie

Destylacja wiedzy przenosi kompetencje z dużego, drogiego modelu-nauczyciela do małego, taniego modelu-ucznia. W klasycznym ujęciu Hintona z 2015 r. uczeń dopasowuje się do "miękkich" rozkładów prawdopodobieństwa nauczyciela, ale zamknięte API (GPT-4, Gemini, Claude) nie udostępniają logitów - więc w praktyce destylacja sprowadza się do generowania syntetycznych par pytanie-odpowiedź i douczenia na nich (SFT, Supervised Fine-Tuning, czyli douczanie modelu na gotowych przykładach). Koszty bywają szokująco niskie: Stanford Alpaca odtworzył zachowanie modelu OpenAI za mniej niż 600 USD ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵), a Vicuna-13B osiągnął ponad 90% jakości ChatGPT za około 300 USD treningu ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵). Wniosek dla inwestora: wygrywają ci z tanim dostępem do silnego nauczyciela (laby chińskie i akademickie), a tracą właściciele modeli zamkniętych, bo ich przewaga jest replikowana za ułamek kosztu - DeepSeek-R1 udostępnił 6 destylowanych modeli od 1.5B do 70B parametrów ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵). Granica między legalnym "uczeniem na outputach" a naruszeniem warunków usługi pozostaje sporna.

## Definicja klasyczna: teacher-student, soft labels, temperatura, dywergencja KL

Pojęcie destylacji wiedzy sformalizowali Geoffrey Hinton, Oriol Vinyals i Jeff Dean ([arXiv:1503.02531](https://arxiv.org/abs/1503.02531) 🔵) w pracy "Distilling the Knowledge in a Neural Network" opublikowanej w 2015 r. ([arXiv:1503.02531](https://arxiv.org/abs/1503.02531) 🔵). Mechanizm opiera się na temperaturze T w warstwie softmax: domyślnie T=1 ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵), a podniesienie jej do T=20 w eksperymentach na zbiorze MNIST "zmiękcza" rozkład i pozwala przekazać uczniowi znacznie więcej wiedzy ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵). Ponieważ gradienty miękkich celów skalują się jak 1/T^2, autorzy mnożą je przez T^2 przy łączeniu twardych i miękkich etykiet ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵).

Siła metody jest mierzalna: duża sieć na MNIST popełniała 67 błędów testowych, mniejsza sieć bez regularyzacji aż 146 błędów, ale ta sama mała sieć ucząca się dopasowywać miękkie cele nauczyciela przy T=20 spadła do zaledwie 74 błędów ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵). Co więcej, mając tylko 3% danych (około 20 mln przykładów) uczeń na miękkich celach odzyskiwał niemal całą informację z pełnego zbioru, podczas gdy uczenie na twardych etykietach prowadziło do silnego przeuczenia ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵). W zadaniu rozpoznawania mowy destylowano zespół 10 modeli ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵) o łącznie około 85M parametrach ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵) przy bazowym Word Error Rate 10.9% ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵).

Różnica między soft labels a hard labels jest sednem metody. Uczeń optymalizuje 2 funkcje celu naraz ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵): entropię krzyżową z miękkimi celami nauczyciela (przy podwyższonej T) oraz entropię krzyżową z prawdziwymi etykietami liczoną przy T=1 ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵), w eksperymentach mowy z wagą 0.5 na członie twardym ([Hinton i in.](https://arxiv.org/pdf/1503.02531.pdf) 🔵). Dywergencja KL (Kullbacka-Leiblera, miara rozbieżności dwóch rozkładów prawdopodobieństwa) pojawia się tu jako miara odległości między rozkładem ucznia a nauczyciela i przy ustalonym nauczycielu jest równoważna entropii krzyżowej. Dla inwestora liczy się jedno: to matematyka sprzed dekady, dobrze opisana i powszechnie dostępna - nie tajny patent, lecz standardowe narzędzie, które potrafi odtworzyć każdy kompetentny zespół.

## Black-box vs white-box: brak dostępu do logitów w zamkniętych API

W wariancie white-box uczeń ma pełny dostęp do reprezentacji wewnętrznych lub prawdopodobieństw token po tokenie. Historycznie API OpenAI udostępniało jedynie top-5 logitów dla każdego tokenu ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵) - to obserwacja z czasów pracy nad Orcą, która plasowała ówczesne API gdzieś pomiędzy pełnym white-box a czystym black-box. We współczesnych zamkniętych modelach logity pozostają jednak niedostępne, więc realny scenariusz to czysty black-box.

W wariancie black-box - dotyczącym zamkniętych modeli OpenAI GPT-4/ChatGPT, Google Gemini i Anthropic Claude - liczba dostępnych logitów spada do 0 ([arXiv:2511.10643](https://arxiv.org/abs/2511.10643) 🔵), bo uczeń uczy się wyłącznie z tekstowych odpowiedzi nauczyciela, bez wglądu w jego logity czy parametry ([arXiv:2511.10643](https://arxiv.org/abs/2511.10643) 🔵). Standardowym podejściem jest tu 1 metoda - SeqKD, czyli nadzorowane dotrenowanie (SFT) na odpowiedziach nauczyciela ([arXiv:2511.10643](https://arxiv.org/abs/2511.10643) 🔵). To właśnie sequence-level data distillation: synteza par Q&A, a nie klasyczne dopasowanie logitów. Dodatkowym argumentem przeciw klasycznej destylacji na logitach między niezależnymi modelami jest wymóg wspólnego słownika - KL-divergence zakłada, że uczeń i nauczyciel dzielą ten sam zbiór tokenów, co jest niepraktyczne dla współczesnych LLM o różnych tokenizatorach ([arXiv:2402.12030](https://arxiv.org/html/2402.12030v3) 🔵).

## Taksonomia: response-based, feature-based, relation-based

Literatura dzieli destylację na trzy rodziny. Response-based knowledge distillation wprowadzono jako pierwsze - strata destylacyjna jest tu zdefiniowana jako dywergencja Kullbacka-Leiblera między predykcją ucznia a predykcją nauczyciela ([arXiv:2306.10687](http://arxiv.org/html/2306.10687) 🔵); to dokładnie schemat z pracy Hintona i podstawa black-box SFT. Feature-based knowledge distillation zamiast finalnego wyjścia przenosi pośrednie reprezentacje (cechy) wyuczone przez nauczyciela ([arXiv:2306.10687](https://arxiv.org/html/2306.10687) 🔵) - wymaga to dostępu white-box do warstw ukrytych. Relation-based knowledge distillation modeluje relacje między próbkami lub warstwami, a przegląd Gou i in. zestawia różne kategorie tej wiedzy w osobnej tabeli ([arXiv:2006.05525](https://arxiv.org/pdf/2006.05525v4.pdf) 🔵). Kluczowy wniosek dla "ataku na zamknięte API": tylko response-based jest realnie wykonalne bez dostępu do wnętrza nauczyciela.

## Data distillation i dane syntetyczne: od Self-Instruct po DeepSeek-R1

Trzon współczesnej destylacji to generowanie danych przez nauczyciela. Self-Instruct startuje z 175 ręcznie napisanych zadań-zalążków ([Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵) i w iteracyjnym bootstrappingu generuje ponad 52 445 instrukcji ([Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵) oraz około 82 000 par wejście-wyjście ([Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵), filtrując duplikaty progiem podobieństwa ROUGE-L 0.7 ([Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵). Efekt: model GPT3SELF-INST przewyższa bazowy GPT-3 o 33.1% na SUPERNI i zostaje już tylko 5% za InstructGPT-001 ([Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵). To pokazuje, że rejection sampling i self-instruct potrafią zbliżyć tani model do komercyjnego nauczyciela.

Najgłośniejszym przykładem destylacji rozumowania (chain-of-thought) jest DeepSeek-R1. Punktem wyjścia był DeepSeek-R1-Zero trenowany czystym RL algorytmem GRPO: jego wynik AIME 2024 pass@1 wzrósł z 15.6% do 71.0% ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵), a z głosowaniem większościowym cons@64 doszedł do 86.7% ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵). Dla finalnego R1 zastosowano cold-start oraz rejection sampling: zebrano około 600k próbek związanych z rozumowaniem ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵) i około 200k próbek nie-rozumowych ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵), co dało zbiór SFT około 800k próbek, na którym dotrenowano DeepSeek-V3-Base przez 2 epoki ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵). Najważniejsze dla komodytyzacji: DeepSeek udostępnił 6 destylowanych checkpointów - 1.5B, 7B, 8B, 14B, 32B i 70B - opartych na Qwen2.5 i Llama3 ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵). Mały DeepSeek-R1-Distill-Qwen-7B uzyskał 55.5% na AIME 2024, przewyższając QwQ-32B-Preview ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵), a wersja 32B osiągnęła 72.6% na AIME 2024, 94.3% na MATH-500 i 57.2% na LiveCodeBench ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵) - poziom porównywalny z o1-mini.

## Precedensy akademickie i ich nauczyciele: Alpaca, Vicuna, Orca, WizardLM

Stanford Alpaca to wzorcowy przypadek black-box data distillation. Z modelu OpenAI text-davinci-003 wygenerowano 52 000 demonstracji instrukcji ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵) kosztem mniej niż 500 USD na API ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵), dotrenowano LLaMA 7B za mniej niż 100 USD ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵), a całość reprodukcji kosztowała poniżej 600 USD ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵). W ślepym porównaniu Alpaca wygrała 90 do 89 starć z text-davinci-003 ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵) - czyli dorównała swojemu nauczycielowi.

Vicuna poszła dalej, ucząc się na 70 000 konwersacji użytkowników z ChatGPT zebranych z ShareGPT ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵). Przy ocenie sędzią GPT-4 Vicuna-13B osiągnęła ponad 90% jakości ChatGPT i Bard ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵), a koszt treningu wyniósł około 300 USD dla wersji 13B ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵) i około 140 USD dla 7B ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵), przy rozszerzeniu kontekstu do 2048 tokenów ([LMSYS](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵).

Microsoft Orca wprowadził explanation tuning na danych GPT-4. Model ma 13B parametrów ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵), uczył się na 5M odpowiedzi ChatGPT, z których 1M dopróbkowano odpowiedziami GPT-4 ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵). Orca przebił Vicunę-13B o ponad 100% na BigBench Hard ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵) i o 42% na AGIEval ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵). Ekonomię destylacji widać w cennikach Azure cytowanych w pracy: 0.002 USD za 1K tokenów ChatGPT oraz 0.03 USD za 1K promptowych tokenów GPT-4 8K ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵). WizardLM zastosował Evol-Instruct, dotrenowując LLaMA 7B na podzbiorze 70K ewoluowanych instrukcji wygenerowanych przez ChatGPT ([WizardLM](https://arxiv.org/pdf/2308.10792v4.pdf) 🔵), co zajęło około 70 godzin na 8 GPU V100 ([WizardLM](https://arxiv.org/pdf/2308.10792v4.pdf) 🔵); model dawał odpowiedzi równe lub lepsze od ChatGPT na 67% próbek testowych ([WizardLM](https://arxiv.org/pdf/2308.10792v4.pdf) 🔵) i bił Alpacę o +6.2% na zbiorze Evol-Instruct ([WizardLM](https://arxiv.org/pdf/2308.10792v4.pdf) 🔵). Wspólny mianownik tych precedensów jest dla inwestora wymowny: już w 2023 r. kilkaset dolarów i cudze API wystarczały, by zbliżyć tani model otwarty do czołowego komercyjnego nauczyciela - bariera wejścia do modelu o przyzwoitej jakości praktycznie runęła.

## Różnica: destylacja vs kradzież wag vs model extraction vs fine-tuning vs RLHF/RLAIF vs merging

Destylacja (uczenie na outputach) to coś innego niż model extraction/stealing, czyli odtwarzanie samych wag z API. Praca Carliniego i współautorów pokazała, że za mniej niż 20 USD można wydobyć całą macierz projekcji modeli OpenAI Ada i Babbage ([arXiv:2403.06634](https://arxiv.org/abs/2403.06634) 🔵), ustalając ich ukryte wymiary na 1024 (Ada) i 2048 (Babbage) ([arXiv:2403.06634](https://arxiv.org/abs/2403.06634) 🔵). Dla GPT-3.5-turbo oszacowano koszt odtworzenia całej macierzy projekcji na poniżej 2000 USD ([arXiv:2403.06634](https://arxiv.org/abs/2403.06634) 🔵), a niezależne omówienie podaje, że odtworzenie macierzy projekcji GPT-4 kosztowałoby również około 2000 USD ([arXiv:2402.17012](https://arxiv.org/html/2402.17012v3) 🟠). To jednak nadal tylko fragment modelu - nie pełna kradzież wag.

Rozróżnienia pojęciowe bez twardej liczby opierają się na typie sygnału treningowego: fine-tuning to nadzorowany trening na parach (wejście, wyjście); RLHF (Reinforcement Learning from Human Feedback) to uczenie ze wzmocnieniem na preferencjach ludzkich; RLAIF (Reinforcement Learning from AI Feedback) zastępuje ludzkie preferencje feedbackiem generowanym przez model; a model merging łączy wagi wielu modeli (SLERP, TIES, DARE) bez generowania jakichkolwiek danych przez nauczyciela. Destylacja black-box jest więc szczególnym przypadkiem fine-tuningu, w którym etykiety pochodzą z modelu, a nie od człowieka - i tym różni się od kradzieży wag czy mergingu.

## Symetria: laboratoria USA też destylują i używają syntetyki

Destylacja i dane syntetyczne nie są wyłącznie chińskim narzędziem - amerykańskie laby robią to samo. Microsoft Phi zapoczątkował paradygmat danych "podręcznikowej jakości": Phi-1 (2023) ma 1.3B parametrów ([przegląd](https://arxiv.org/pdf/2601.14053) 🟠) i trenował na zaledwie 6B tokenów wobec 300B GPT-3 ([przegląd](https://arxiv.org/pdf/2601.14053) 🟠), osiągając 50.6% na HumanEval ([przegląd](https://arxiv.org/pdf/2601.14053) 🟠). Phi-2 ma 2.7B parametrów ([przegląd](https://arxiv.org/pdf/2601.14053) 🟠) trenowanych na 1.4T tokenów ([przegląd](https://arxiv.org/pdf/2601.14053) 🟠). Najmocniejszym dowodem symetrii jest Phi-4: model 14B parametrów ([arXiv:2412.08905](https://arxiv.org/abs/2412.08905) 🔵), w którym dane syntetyczne stanowią 40% mieszanki tokenów ([Microsoft](https://arxiv.org/pdf/2412.08905v1.pdf) 🔵), trenowany na 9.8T tokenów ([przegląd](https://arxiv.org/pdf/2503.22732v1) 🟠) przez 21 dni na 1920 GPU H100-80G ([przegląd](https://arxiv.org/pdf/2503.22732v1) 🟠).

Komodytyzację po stronie USA widać też w cennikach małych modeli. GPT-4o mini, wydany 18 lipca 2024 r. ([OpenAI](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/) 🔵), kosztuje 0.15 USD za 1M tokenów wejściowych i 0.60 USD za 1M tokenów wyjściowych ([OpenAI](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/) 🔵), osiąga 82% na MMLU ([OpenAI](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/) 🔵) i obsługuje okno 128K tokenów ([OpenAI](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/) 🔵); niezależne szacunki przypisują mu około 8B aktywnych parametrów ([arXiv:2512.12812](https://arxiv.org/html/2512.12812v1) 🟠). Model o4-mini, wydany 16 kwietnia 2025 r. ([cennik](https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini) 🟠), kosztuje 1.10 USD za 1M tokenów wejściowych i 4.40 USD za 1M wyjściowych ([cennik](https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini) 🟠). Google Gemini 2.0 Flash to 0.10 USD wejścia i 0.40 USD wyjścia za 1M tokenów ([cennik Gemini](https://www.tldl.io/resources/google-gemini-api-pricing) 🟠), z oknem 1M tokenów ([cennik Gemini](https://www.tldl.io/resources/google-gemini-api-pricing) 🟠) i przewagą 13.5% nad Gemini 1.5 Flash na MMLU-Pro ([arXiv:2512.12812](https://arxiv.org/html/2512.12812v1) 🟠). Wreszcie self-distillation jako technika ogólna, nie wyłącznie amerykańska - dobrze widać kierunek transferu na przykładzie chińskiej rodziny DeepSeek: model rozumujący R1 powstał przez RL na bazie DeepSeek-V3-Base, z gotowego R1 destylowano potem małe modele R1-Distill, a finalny DeepSeek-V3 - 671B parametrów MoE i 37B aktywowanych ([DeepSeek](https://api-docs.deepseek.com/news/news1226) 🔵) - dotrenowano już na danych wygenerowanych przez R1. To osobne wątki, a nie destylacja R1 z własnego V3.

## Ograniczenia: zapominanie, overfitting do stylu nauczyciela, sufit nauczyciela

Destylacja ma trzy systematyczne słabości. Pierwsza to katastroficzne zapominanie: gdy do procesu dokłada się kolejnych nauczycieli, dotychczasowa wiedza ucznia może zostać nadpisana ([SciEngine](https://www.sciengine.com/parse/pdf/2096-7004/BB263D7355714CE3AAF71BCF521ABFB1.pdf) 🔴) - to jednak źródło słabego tieru i bez ustandaryzowanej miary.

Druga, najlepiej udokumentowana, to overfitting do stylu nauczyciela - uczeń kopiuje formę, nie kompetencję. Microsoft Orca pokazał, że sędzia GPT-4 przypisywał Vicunie 92% jakości ChatGPT ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵), ale rzetelna ocena na egzaminach wobec etykiet ludzkich dawała już tylko 64% ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵), a na trudnym BigBench-hard zaledwie 48% jakości ChatGPT ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵). Praca Gudibande i in. "The False Promise of Imitating Proprietary LLMs" trenowała modele imitujące ChatGPT na od 0.3M do 150M tokenów imitacji ([arXiv:2305.15717](https://arxiv.org/abs/2305.15717) 🔵) i pokazała, że na zadaniach słabo pokrytych w danych imitacji luka do nauczyciela prawie się nie domyka ([arXiv:2305.15717](https://arxiv.org/abs/2305.15717) 🔵).

Trzecia to sufit kompetencji nauczyciela: destylowany uczeń jest zwykle lepszy od modelu trenowanego od zera tej samej wielkości, ale typowo nie sięga poziomu większego nauczyciela ([przegląd](https://arxiv.org/pdf/2310.02421.pdf) 🟠). To częściowo broni właścicieli najlepszych modeli: dopóki uczeń nie przebija nauczyciela, lider, który stale podnosi poprzeczkę, zachowuje wyprzedzenie - choć z każdą generacją coraz węższe.

## Kontrowersje

**Czy "destylacja z API" to technicznie destylacja, czy fine-tuning na syntetyce?**

Strona A (to nadal destylacja): black-box distillation z definicji tworzy ucznia, ucząc go wyłącznie z tekstowych wyjść własnościowego nauczyciela, bez dostępu do logitów i parametrów - liczba wymaganych logitów wynosi 0 ([arXiv:2511.10643](https://arxiv.org/abs/2511.10643) 🔵). Strona B (to de facto SFT na syntetyce): hard-label knowledge distillation jest "w istocie formą nadzorowanego dotrenowania" stosowaną, gdy nauczyciel jest czarną skrzynką - czyli równoważną z 1 metodą SFT ([arXiv:2401.07013](https://arxiv.org/abs/2401.07013) 🔵). Synteza: większość prac używa terminu "distillation" dla uczenia na outputach niezależnie od dostępu do logitów, zaznaczając jednocześnie, że jest to przypadek graniczny (lambda=0 w Universal Logit Distillation), który technicznie redukuje się do SFT na danych syntetycznych. Nazwa bywa więc myląca, ale jest powszechnie akceptowana.

**Czy bez logitów można replikować capability i czy uczeń może przewyższyć nauczyciela?**

Strona A (uczeń dorównuje lub przewyższa): DeepSeek-R1-Distill-Qwen-32B osiągnął 72.6% na AIME 2024, wynik porównywalny z o1-mini i bijący wcześniejsze modele open-source ([DeepSeek-AI](https://arxiv.org/pdf/2501.12948.pdf) 🔵). Microsoft podaje wprost, że Phi-4 istotnie przewyższa swój model-nauczyciel w zadaniach STEM-QA, co według autorów wykracza poza samą destylację ([arXiv:2412.08905](https://arxiv.org/abs/2412.08905) 🔵). Strona B (brak logitów ogranicza transfer): wcześniejsze prace nad modelami open-box pokazują, że bogatsze sygnały - logity, reprezentacje pośrednie, stany uwagi - istotnie poprawiają destylację, czyli czyste odpowiedzi tekstowe niosą mniej ([Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵). Gudibande i in. dowodzą, że modele imitacyjne domykają znikomą część (bliską 0) luki do ChatGPT na zadaniach słabo reprezentowanych w danych imitacji ([arXiv:2305.15717](https://arxiv.org/abs/2305.15717) 🔵). Obie strony są więc prawdziwe: uczeń może przewyższyć nauczyciela w wąsko pokrytych domenach, ale nie odtworzy szerokiej kompetencji z samych odpowiedzi.

**Gdzie kończy się legalne "uczenie na outputach", a zaczyna "kradzież"?**

Brak ogólnie obowiązującej regulacji - granica jest umowna, nie ustawowa, i zależy od warunków usługi danego dostawcy. Po jednej stronie stoi 1 klauzula zakazu konkurencji w warunkach OpenAI: dane instrukcji Alpaki pochodzą z text-davinci-003, którego TOS zakazuje budowy modeli konkurujących z OpenAI ([Stanford CRFM](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵). Po drugiej stronie DeepSeek wydał R1 na licencji MIT z 1 jawnym zezwoleniem: "Distill & commercialize freely", a wyjścia z API mogą być używane do fine-tuningu i destylacji ([DeepSeek](https://api-docs.deepseek.com/news/news250120) 🔵). Nie istnieje publicznie opisany algorytmiczny test odróżniający intencjonalną destylację od przypadkowej kontaminacji danych webowych - w praktyce sprowadza się to do audytu źródeł danych treningowych. Rozbieżność jest więc realna: ta sama technika jest zakazana warunkami jednego dostawcy i wprost dozwolona licencją drugiego.

## Źródła

- [arXiv:1503.02531 - Distilling the Knowledge in a Neural Network (Hinton, Vinyals, Dean)](https://arxiv.org/abs/1503.02531) 🔵 - kanoniczna definicja destylacji, temperatura, soft/hard targets
- [arXiv:2511.10643 - black-box distillation](https://arxiv.org/abs/2511.10643) 🔵 - definicja uczenia z samych wyjść tekstowych, SeqKD
- [arXiv:2402.12030](https://arxiv.org/html/2402.12030v3) 🔵 - wymóg wspólnego słownika przy KL-divergence
- [arXiv:2306.10687](http://arxiv.org/html/2306.10687) 🔵 - taksonomia response/feature-based KD
- [arXiv:2006.05525 - Knowledge Distillation: A Survey (Gou i in.)](https://arxiv.org/pdf/2006.05525v4.pdf) 🔵 - relation-based KD
- [arXiv:2212.10560 - Self-Instruct](https://arxiv.org/pdf/2212.10560.pdf) 🔵 - generowanie instrukcji, seed 175, próg ROUGE-L
- [Stanford CRFM - Alpaca](https://crfm.stanford.edu/2023/03/13/alpaca.html) 🔵 - koszty <600 USD, text-davinci-003, TOS
- [LMSYS - Vicuna](https://lmsys.org/blog/2023-03-30-vicuna/) 🔵 - ShareGPT 70K, koszt 300/140 USD, 90% jakości
- [arXiv:2306.02707 - Microsoft Orca](https://arxiv.org/pdf/2306.02707.pdf) 🔵 - explanation tuning GPT-4, luka GPT-4 judge vs human labels
- [arXiv:2308.10792 - WizardLM Evol-Instruct](https://arxiv.org/pdf/2308.10792v4.pdf) 🔵 - 70K instrukcji, 67% vs ChatGPT
- [arXiv:2501.12948 - DeepSeek-R1](https://arxiv.org/pdf/2501.12948.pdf) 🔵 - GRPO, cold-start, 6 destylowanych modeli, benchmarki
- [arXiv:2403.06634 - model extraction (Carlini i in.)](https://arxiv.org/abs/2403.06634) 🔵 - wydobycie macierzy projekcji za <20 USD
- [arXiv:2402.17012](https://arxiv.org/html/2402.17012v3) 🟠 - oszacowanie kosztu wydobycia macierzy GPT-4
- [arXiv:2412.08905 - Phi-4](https://arxiv.org/abs/2412.08905) 🔵 - 14B, przewyższenie nauczyciela w STEM-QA
- [Microsoft Phi-4 (PDF)](https://arxiv.org/pdf/2412.08905v1.pdf) 🔵 - 40% danych syntetycznych
- [przegląd Phi (PDF)](https://arxiv.org/pdf/2601.14053) 🟠 - Phi-1/Phi-2 parametry i tokeny
- [przegląd treningu Phi-4](https://arxiv.org/pdf/2503.22732v1) 🟠 - 9.8T tokenów, 1920 H100, 21 dni
- [OpenAI - GPT-4o mini](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/) 🔵 - cennik, 82% MMLU, 128K
- [cennik o4-mini](https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini) 🟠 - ceny i data wydania o4-mini
- [arXiv:2512.12812](https://arxiv.org/html/2512.12812v1) 🟠 - szacunek 8B parametrów GPT-4o mini, przewaga Gemini 2.0 Flash
- [cennik Gemini](https://www.tldl.io/resources/google-gemini-api-pricing) 🟠 - ceny i okno Gemini 2.0 Flash
- [DeepSeek-V3 news](https://api-docs.deepseek.com/news/news1226) 🔵 - 671B/37B parametrów
- [DeepSeek-R1 news](https://api-docs.deepseek.com/news/news250120) 🔵 - licencja MIT, zgoda na destylację z API
- [arXiv:2305.15717 - The False Promise of Imitating Proprietary LLMs (Gudibande i in.)](https://arxiv.org/abs/2305.15717) 🔵 - 0.3M-150M tokenów, luka się nie domyka
- [SciEngine](https://www.sciengine.com/parse/pdf/2096-7004/BB263D7355714CE3AAF71BCF521ABFB1.pdf) 🔴 - katastroficzne zapominanie przy wielu nauczycielach
- [arXiv:2310.02421](https://arxiv.org/pdf/2310.02421.pdf) 🟠 - sufit kompetencji nauczyciela
- [arXiv:2401.07013](https://arxiv.org/abs/2401.07013) 🔵 - hard-label KD jako forma SFT

## Dane źródłowe

- `2015` | https://arxiv.org/abs/1503.02531 | primary | "arXiv:1503.02531v1 [stat.ML] 9 Mar 2015"
- `3 autorów (Hinton, Vinyals, Dean)` | https://arxiv.org/abs/1503.02531 | primary | "Geoffrey Hinton, Oriol Vinyals, Jeff Dean"
- `T=1` | https://arxiv.org/pdf/1503.02531.pdf | primary | "where T is a temperature that is normally set to 1."
- `T=20` | https://arxiv.org/pdf/1503.02531.pdf | primary | "soft targets can transfer a great deal of knowledge to the distilled model... at a temperature of 20."
- `1/T^2` | https://arxiv.org/pdf/1503.02531.pdf | primary | "the magnitudes of the gradients produced by the soft targets scale as 1/T^2 it is important to multiply them by T^2"
- `67 błędów` | https://arxiv.org/pdf/1503.02531.pdf | primary | "This net achieved 67 test errors whereas a smaller net with two hidden layers of 800 rectified linear hidden units and no regularization achieved 146 errors."
- `146 błędów` | https://arxiv.org/pdf/1503.02531.pdf | primary | "a smaller net with two hidden layers of 800 rectified linear hidden units and no regularization achieved 146 errors."
- `74 błędy` | https://arxiv.org/pdf/1503.02531.pdf | primary | "regularized solely by adding the additional task of matching the soft targets produced by the large net at a temperature of 20, it achieved 74 test errors."
- `3%` | https://arxiv.org/pdf/1503.02531.pdf | primary | "with only 3% of the data (about 20M examples)... the same model trained with soft targets is able to recover almost all the information in the full training set."
- `85M parametrów` | https://arxiv.org/pdf/1503.02531.pdf | primary | "The total number of parameters is about 85M."
- `10 modeli ensemble` | https://arxiv.org/pdf/1503.02531.pdf | primary | "We trained 10 separate models to predict P(ht|st;theta)..."
- `10.9% WER` | https://arxiv.org/pdf/1503.02531.pdf | primary | "a Word Error Rate (WER) of 10.9% on our development."
- `2 funkcje celu` | https://arxiv.org/pdf/1503.02531.pdf | primary | "a better way is to simply use a weighted average of two different objective functions."
- `T=1 (hard target)` | https://arxiv.org/pdf/1503.02531.pdf | primary | "the cross entropy with the correct labels... computed using exactly the same logits in softmax of the distilled model but at a temperature of 1."
- `0.5 waga` | https://arxiv.org/pdf/1503.02531.pdf | primary | "used a relative weight of 0.5 on the cross-entropy for the hard targets"
- `5 (top-5 logitów OpenAI)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "OpenAI API's do give access to the top-5 logits for each [token]."
- `0 logitów (black-box)` | https://arxiv.org/abs/2511.10643 | primary | "learning from a proprietary teacher model's text outputs alone, without access to its internal logits or parameters."
- `1 metoda SeqKD/SFT` | https://arxiv.org/abs/2511.10643 | primary | "The standard approach for this scenario, SeqKD, performs supervised fine-tuning (SFT) on the teacher's responses."
- `wspólny słownik (KL)` | https://arxiv.org/html/2402.12030v3 | primary | "employing KL divergence necessitates that both student and teacher share the same vocabulary, a requirement impractical with current large language models (LLMs)."
- `response-based KD` | http://arxiv.org/html/2306.10687 | primary | "Response-based knowledge is first introduced by [14], in which the distillation loss is defined as the Kullback-Leibler divergence between the student's prediction and the teacher's prediction."
- `feature-based KD` | https://arxiv.org/html/2306.10687 | primary | "feature-based knowledge distillation involves transferring intermediate representations (features) learned by the teacher model to the student."
- `relation-based KD` | https://arxiv.org/pdf/2006.05525v4.pdf | primary | "A summary of different categories of relation-based knowledge is shown in Table 2."
- `175 seed` | https://arxiv.org/pdf/2212.10560.pdf | primary | "starts off with a limited (e.g., 175 in our study) seed set of manually-written tasks."
- `52 445 instrukcji` | https://arxiv.org/pdf/2212.10560.pdf | primary | "We generate a total of over 52K instructions and more than 82K instances corresponding to these instructions."
- `82 000 par` | https://arxiv.org/pdf/2212.10560.pdf | primary | "paired with about 82K instance inputs and target outputs."
- `0.7 ROUGE-L` | https://arxiv.org/pdf/2212.10560.pdf | primary | "if the ROUGE-L similarity of a new instruction to any other instruction is less than 0.7, it will be accepted into the task pool."
- `33.1%` | https://arxiv.org/pdf/2212.10560.pdf | primary | "GPT3SELF-INST outperforms GPT3 (the original model) by a large margin (+33.1%)"
- `5% luka` | https://arxiv.org/pdf/2212.10560.pdf | primary | "leaving only a 5% gap behind InstructGPT001."
- `52 000 (Alpaca)` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "Alpaca 7B, a model fine-tuned from the LLaMA 7B model on 52K instruction-following demonstrations."
- `<500 USD (dane Alpaca)` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "52K unique instructions and the corresponding outputs, which costed less than $500 using the OpenAI API."
- `<100 USD (fine-tuning Alpaca)` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "fine-tuning a 7B LLaMA model took 3 hours on 8 80GB A100s, which costs less than $100"
- `<600 USD (Alpaca razem)` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "surprisingly small and easy/cheap to reproduce (<600$)."
- `90 vs 89` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "Alpaca wins 90 versus 89 comparisons against text-davinci-003."
- `70 000 (ShareGPT)` | https://lmsys.org/blog/2023-03-30-vicuna/ | primary | "After fine-tuning Vicuna with 70K user-shared ChatGPT conversations..."
- `90% jakości (Vicuna)` | https://lmsys.org/blog/2023-03-30-vicuna/ | primary | "Vicuna-13B achieves more than 90% quality of OpenAI ChatGPT and Google Bard."
- `300 USD (Vicuna-13B)` | https://lmsys.org/blog/2023-03-30-vicuna/ | primary | "The cost of training Vicuna-13B is around $300."
- `140 USD (Vicuna-7B)` | https://lmsys.org/blog/2023-03-30-vicuna/ | primary | "slashes costs for training the 7B model from $500 to around $140."
- `2048 tokenów` | https://lmsys.org/blog/2023-03-30-vicuna/ | primary | "we expand the max context length from 512 in alpaca to 2048."
- `13B (Orca)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "we develop Orca, a 13-billion parameter model that learns to imitate the reasoning process of LFMs."
- `5M odpowiedzi ChatGPT` | https://arxiv.org/pdf/2306.02707.pdf | primary | "We collect 5 million ChatGPT responses, from which 1 million is further sampled to acquire GPT-4 responses."
- `1M odpowiedzi GPT-4` | https://arxiv.org/pdf/2306.02707.pdf | primary | "from which 1 million is further sampled to acquire GPT-4 responses."
- `100% nad Vicuna (BBH)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "Orca surpasses... Vicuna-13B by more than 100% in complex zero-shot reasoning benchmarks like BigBench Hard (BBH)."
- `42% nad Vicuna (AGIEval)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "and 42% on AGIEval."
- `0.002 USD/1K (ChatGPT Azure)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "ChatGPT: $0.002 per 1000 token."
- `0.03 USD/1K (GPT-4 8K prompt)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "GPT-4 (8K): $0.03 (prompt), $0.06 (token completion) per 1000 tokens."
- `70K (WizardLM)` | https://arxiv.org/pdf/2308.10792v4.pdf | primary | "fine-tuned on a subset (with 70K) of Evol-Instruct."
- `70 godzin (8x V100)` | https://arxiv.org/pdf/2308.10792v4.pdf | primary | "The fine-tuning process takes approximately 70 hours on 3 epochs based on an 8 V100 GPU."
- `67% (WizardLM vs ChatGPT)` | https://arxiv.org/pdf/2308.10792v4.pdf | primary | "generates equal or better responses on 67% test samples compared to ChatGPT."
- `+6.2% nad Alpaca` | https://arxiv.org/pdf/2308.10792v4.pdf | primary | "WizardLM gains performance boosts compared to Alpaca by +6.2%, +5.3% on the Evol-Instruct testset"
- `15.6% AIME (R1-Zero start)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "the pass@1 score on AIME 2024 increases from 15.6% to 71.0%."
- `71.0% AIME (R1-Zero po RL)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "the pass@1 score on AIME 2024 increases from 15.6% to 71.0%."
- `86.7% AIME cons@64` | https://arxiv.org/pdf/2501.12948.pdf | primary | "with majority voting, the score further improves to 86.7%."
- `600k próbek reasoning` | https://arxiv.org/pdf/2501.12948.pdf | primary | "In total, we collect about 600k reasoning related training [samples]."
- `200k próbek non-reasoning` | https://arxiv.org/pdf/2501.12948.pdf | primary | "we collected a total of approximately 200k training samples that are unrelated to [reasoning]."
- `800k zbiór SFT` | https://arxiv.org/pdf/2501.12948.pdf | primary | "We fine-tune DeepSeek-V3-Base for two epochs using the above curated dataset of about 800k [samples]."
- `6 destylowanych modeli` | https://arxiv.org/pdf/2501.12948.pdf | primary | "We open-source distilled 1.5B, 7B, 8B, 14B, 32B, and 70B checkpoints based on Qwen2.5 and Llama3 series."
- `55.5% AIME (Distill-Qwen-7B)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "DeepSeek-R1-Distill-Qwen-7B achieves 55.5% on AIME 2024, surpassing QwQ-32B-Preview."
- `72.6% AIME (Distill-Qwen-32B)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "DeepSeek-R1-Distill-Qwen-32B scores 72.6% on AIME 2024, 94.3% on MATH-500, and 57.2% on LiveCodeBench."
- `94.3% MATH-500 (Distill-Qwen-32B)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "94.3% on MATH-500"
- `57.2% LiveCodeBench (Distill-Qwen-32B)` | https://arxiv.org/pdf/2501.12948.pdf | primary | "57.2% on LiveCodeBench."
- `<20 USD (Ada/Babbage)` | https://arxiv.org/abs/2403.06634 | primary | "For under $20 USD, our attack extracts the entire projection matrix of OpenAI's Ada and Babbage language models."
- `1024 (wymiar Ada)` | https://arxiv.org/abs/2403.06634 | primary | "these black-box models have a hidden dimension of 1024 and 2048, respectively."
- `2048 (wymiar Babbage)` | https://arxiv.org/abs/2403.06634 | primary | "these black-box models have a hidden dimension of 1024 and 2048, respectively."
- `<2000 USD (GPT-3.5-turbo)` | https://arxiv.org/abs/2403.06634 | primary | "estimate it would cost under $2,000 in queries to recover the entire projection matrix."
- `~2000 USD (GPT-4 macierz)` | https://arxiv.org/html/2402.17012v3 | secondary | "estimate it would only cost $2,000 to obtain the projection matrix of OpenAI's GPT-4."
- `1.3B (Phi-1)` | https://arxiv.org/pdf/2601.14053 | secondary | "Phi-1 (2023, 1.3B parameters) pioneered the 'text-book quality' data paradigm."
- `6B tokenów (Phi-1)` | https://arxiv.org/pdf/2601.14053 | secondary | "6B tokens (vs GPT-3's 300B), but each token carefully selected for educational value."
- `50.6% HumanEval (Phi-1)` | https://arxiv.org/pdf/2601.14053 | secondary | "Achieved 50.6% on HumanEval despite 100x fewer parameters than Codex."
- `2.7B (Phi-2)` | https://arxiv.org/pdf/2601.14053 | secondary | "Phi-2 (2023, 2.7B parameters) expanded the paradigm to general reasoning."
- `1.4T tokenów (Phi-2)` | https://arxiv.org/pdf/2601.14053 | secondary | "A 2.7B model trained on 1.4T tokens achieving 56.3% on MMLU and 61.1% on GSM8K."
- `14B (Phi-4)` | https://arxiv.org/abs/2412.08905 | primary | "We present phi-4, a 14-billion parameter language model."
- `40% syntetyki (Phi-4)` | https://arxiv.org/pdf/2412.08905v1.pdf | primary | "synthetic data which accounts for 40% of the data mixture tokens."
- `9.8T tokenów (Phi-4)` | https://arxiv.org/pdf/2503.22732v1 | secondary | "phi-4, trained on 9.8 trillion tokens and supporting a 16K token context length."
- `1920 GPU H100 (Phi-4)` | https://arxiv.org/pdf/2503.22732v1 | secondary | "required 21 days of training on 1920 H100-80G GPUs."
- `21 dni (Phi-4)` | https://arxiv.org/pdf/2503.22732v1 | secondary | "required 21 days of training on 1920 H100-80G GPUs."
- `0.15 USD/1M input (GPT-4o mini)` | https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/ | primary | "Developers pay 15 cents per 1M input tokens and 60 cents per 1M output tokens."
- `0.60 USD/1M output (GPT-4o mini)` | https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/ | primary | "Developers pay 15 cents per 1M input tokens and 60 cents per 1M output tokens."
- `2024-07-18 (GPT-4o mini)` | https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/ | primary | "Jul 18, 2024 - Developers pay 15 cents per 1M input tokens..."
- `82% MMLU (GPT-4o mini)` | https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/ | primary | "GPT-4o mini achieves an 82% score on MMLU."
- `128K kontekst (GPT-4o mini)` | https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/ | primary | "the model supports a context window of up to 128K tokens."
- `1.10 USD/1M input (o4-mini)` | https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini | secondary | "o4-mini: Input $1.10, Output $4.40."
- `4.40 USD/1M output (o4-mini)` | https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini | secondary | "o4-mini: Input $1.10, Output $4.40."
- `2025-04-16 (o4-mini)` | https://anotherwrapper.com/tools/llm-pricing/gpt-4o-2024-05-13/o4-mini | secondary | "Release Date... 2025-04-16."
- `8B aktywnych (GPT-4o mini)` | https://arxiv.org/html/2512.12812v1 | secondary | "Independent assessments place its effective parameter scale at roughly 8 billion active parameters"
- `0.10 USD/1M input (Gemini 2.0 Flash)` | https://www.tldl.io/resources/google-gemini-api-pricing | secondary | "Gemini 2.0 Flash: $0.10 / $0.40 per 1M tokens."
- `0.40 USD/1M output (Gemini 2.0 Flash)` | https://www.tldl.io/resources/google-gemini-api-pricing | secondary | "Gemini 2.0 Flash: $0.10 / $0.40 per 1M tokens."
- `1M kontekst (Gemini)` | https://www.tldl.io/resources/google-gemini-api-pricing | secondary | "All current Gemini models support 1M token context windows."
- `13.5% (Gemini 2.0 vs 1.5 Flash)` | https://arxiv.org/html/2512.12812v1 | secondary | "Gemini 2.0 Flash exceeds Gemini 1.5 Flash by 13.5 percent... on the MMLU-Pro general capability benchmark."
- `671B (DeepSeek-V3)` | https://api-docs.deepseek.com/news/news1226 | primary | "671B MoE parameters; 37B activated parameters."
- `37B aktywowanych (DeepSeek-V3)` | https://api-docs.deepseek.com/news/news1226 | primary | "671B MoE parameters; 37B activated parameters."
- `92% (Vicuna, GPT-4 judge)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "using GPT-4 as the judge suggests that Vicuna retains 92% of ChatGPT's quality."
- `64% (Vicuna, human labels egzaminy)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "finds Vicuna to retain only 64% of ChatGPT's quality on professional and academic exams."
- `48% (Vicuna, BigBench-hard)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "only 48% of ChatGPT's quality on complex benchmarks like BigBench-hard."
- `0.3M-150M tokenów (Gudibande)` | https://arxiv.org/abs/2305.15717 | primary | "imitation data amounts (0.3M--150M tokens)."
- `bliska 0 luka (imitacja)` | https://arxiv.org/abs/2305.15717 | primary | "imitation models close little to none of the gap from the base LM to ChatGPT on tasks that are not heavily supported in the imitation data."
- `sufit nauczyciela` | https://arxiv.org/pdf/2310.02421.pdf | secondary | "the distilled student model... typically doesn't reach the performance level of the larger teacher model."
- `katastroficzne zapominanie` | https://www.sciengine.com/parse/pdf/2096-7004/BB263D7355714CE3AAF71BCF521ABFB1.pdf | weak | "the existing knowledge of the student model may be overwritten by subsequent information, resulting in catastrophic forgetting."
- `1 (hard-label KD = SFT)` | https://arxiv.org/abs/2401.07013 | primary | "Hard-Label Knowledge Distillation... This approach is essentially a form of supervised fine-tuning and typically employed when the teacher is a black-box model."
- `Phi-4 > nauczyciel (STEM-QA)` | https://arxiv.org/abs/2412.08905 | primary | "phi-4 substantially surpasses its teacher model on STEM-focused QA capabilities, giving evidence that our data-generation and post-training techniques go beyond distillation."
- `richer signals (logity)` | https://arxiv.org/pdf/2306.02707.pdf | primary | "richer signals such as logits, intermediate representations and attention states can significantly improve distillation performance."
- `1 klauzula TOS OpenAI` | https://crfm.stanford.edu/2023/03/13/alpaca.html | primary | "whose terms of use prohibit developing models that compete with OpenAI."
- `1 licencja MIT DeepSeek-R1` | https://api-docs.deepseek.com/news/news250120 | primary | "Code and models are released under the MIT License: Distill & commercialize freely!... API outputs can now be used for fine-tuning & distillation."


