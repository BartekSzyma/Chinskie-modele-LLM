---
tytul: "Skuteczność i udział w użyciu"
sekcja_idx: 6
source_tier: primary
tematy: ["skutecznosc-i-udzial-w-uzyciu"]
data_utworzenia: "2026-06-30"
---
# Skuteczność i udział w użyciu


Chińskie modele open-weight przestały być "tańszą alternatywą" i stały się produkcyjnym standardem dla całych klas zadań. Na benchmarkach rozumowania najlepsze z nich plasują się tuż za czołówką USA - DeepSeek-R1 osiąga 92,9% na MMLU-Redux wobec 93,7% Gemini 2.5 Pro ([raport Qwen3](https://arxiv.org/pdf/2505.09388) 🔵). Ta sekcja weryfikuje tezę "80-90% skuteczności", mierzy udział w użyciu (OpenRouter, Hugging Face) i pokazuje agentowe kodowanie jako przyczółek komodytyzacji.
## W skrócie

Chińskie modele open-weight przestały być "tańszą alternatywą" - dla całych klas zadań są już produkcyjnym standardem. Na większości benchmarków rozumowania i kodowania (MMLU-Pro, GPQA, AIME, MATH-500, LiveCodeBench, SWE-bench) czołowe modele DeepSeek, Qwen, Kimi, GLM, MiniMax i Xiaomi MiMo dzieli od najlepszych modeli USA już tylko kilka punktów procentowych - przy API tańszym o 70-95%. Najmocniejszy dowód komodytyzacji to coding: udział programowania w ruchu OpenRouter skoczył z ~11% (początek 2025) do ponad 50% (połowa 2026), a w tym workloadzie chińskie modele przejęły większość wolumenu tokenów. Tracą na tym marże i benchmarkowa przewaga amerykańskich frontier labów (Anthropic, OpenAI) - choć wciąż dominują w przychodach i ruchu first-party (ChatGPT, Claude.ai); zyskują deweloperzy, agregatorzy inferencji i chińscy producenci wag. Tempo jest gwałtowne - od "błędu zaokrąglenia" (~1,2% tokenów OpenRouter pod koniec 2024) do większości użycia w kilkanaście miesięcy - ale udziały mierzone są niespójnie (~13% średniej rocznej w 2025 wobec ~61-72% w 2026), a benchmarki coraz słabiej oddają realną jakość produkcyjną.

## Benchmarki: chińskie modele vs amerykańskie

Obraz jest jednoznaczny: na klasycznych benchmarkach wiedzy i rozumowania chińskie modele weszły do ścisłej czołówki, a różnice do najlepszych modeli USA są jednocyfrowe.

### MMLU / MMLU-Pro

Na MMLU-Redux czołówka jest praktycznie nierozróżnialna: Gemini 2.5 Pro 93,7% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388), DeepSeek-R1 92,9% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388), Qwen3-235B-A22B (thinking) 92,7% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388) oraz OpenAI-o1 92,8% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388) - czyli najlepszy chiński model rozumujący ustępuje najlepszemu modelowi OpenAI o 0,1 pkt proc. Na trudniejszym MMLU-Pro (wielodziedzinowy test wiedzy, trudniejszy następca MMLU) liderem pozostaje strona amerykańska: Gemini 3.1 Pro 91,2% 🟠 [MDPI](https://www.mdpi.com/2504-4990/8/6/141), Claude Opus 4.6 89,1% 🟠 [MDPI](https://www.mdpi.com/2504-4990/8/6/141), GPT-5.4 87,5% 🟠 [MDPI](https://www.mdpi.com/2504-4990/8/6/141), a DeepSeek-V3.2 osiąga 85,0% (wariant V3.2-Exp, Reasoning Mode bez narzędzi, metryka EM, karta modelu z 29 września 2025; wcześniej liczba ta była błędnie podpięta pod styczniowy paper R1) 🔵 [repo DeepSeek-V3.2-Exp](https://github.com/deepseek-ai/DeepSeek-V3.2-Exp) - kilka punktów za czołówką, ale wciąż w paśmie 85-90%.

### GPQA Diamond

Na GPQA Diamond (pytania naukowe na poziomie doktoratu) Qwen 3.5 (thinking) raportuje aż 89,3% 🟠 [MDPI](https://www.mdpi.com/2504-4990/8/6/141), wyprzedzając Grok 3 (80,2%) 🔵 [OmniScience](https://arxiv.org/pdf/2503.17604), Claude 3.7 thinking (78,2%) 🔵 [OmniScience](https://arxiv.org/pdf/2503.17604) i GPT-o1 (75,7%) 🔵 [OmniScience](https://arxiv.org/pdf/2503.17604). Starszy DeepSeek-R1 z tej samej tabeli to 71,5% 🔵 [OmniScience](https://arxiv.org/pdf/2503.17604) - tu widać, że pokoleniowo modele USA wciąż prowadziły, ale najnowsza generacja chińska już dogania lub wyprzedza.

### AIME / MATH

W matematyce zawodniczej różnica zaciera się prawie całkowicie, choć metodologia jest kluczowa. Z dostępem do interpretera Pythona Claude Opus 4.5 osiąga 100% na AIME 2025 (trudny konkurs matematyczny dla licealistów w USA) 🔵 [Anthropic](https://www.anthropic.com/claude-opus-4-5-system-card), a OpenAI o4-mini 99,5% pass@1 🔵 [OpenAI](https://openai.com/index/introducing-o3-and-o4-mini/). Bez narzędzi Claude Opus 4.6 daje 99,79% 🔵 [system card 4.6](https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf). Po stronie chińskiej DeepSeek-R1-0528 podskoczył na AIME 2025 do 87,5% (+17,5 pkt względem poprzednika) 🔵 [DeepSeek updates](https://api-docs.deepseek.com/updates), a Qwen3-235B-A22B w trybie thinking notuje AIME'24 85,7% i AIME'25 81,5% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388). Na MATH-500 Qwen3-235B-A22B (thinking) sięga 98,0% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388), praktycznie remisując z DeepSeek-R1 97,3% 🔵 [arXiv DeepSeek](https://arxiv.org/abs/2501.12948) i OpenAI o3 97,0% 🟠 [alhertech](https://alhertech.com/en/ai-comparison/o4-mini-vs-o3).

### LiveCodeBench

Na surowym leaderboardzie LiveCodeBench (Pass@1, 1055 zadań) prowadzą modele OpenAI - O4-Mini High 87,30% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json) i O3 High 84,74% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json) - ale tuż za nimi plasuje się DeepSeek-R1-0528 z 84,36% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json) oraz Qwen3-235B-A22B 80,38% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json). Co istotne dla narracji o "skuteczności w codingu", w tym samym zestawieniu modele Anthropic wypadają niżej: Claude-Opus-4 (Thinking) 70,43% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json) i Claude-Sonnet-4 (Thinking) 68,53% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json) - czyli chiński model rozumujący wyprzedza tu czołowe Claude o ~10-14 pkt proc.

### SWE-bench Verified i Pro

SWE-bench Verified to najbliższy realnej pracy benchmark (naprawa zgłoszeń w prawdziwych repozytoriach). Tu czołówkę nadal trzyma Anthropic - Claude Opus 4.6 osiąga 80,84% (max effort), a z modyfikacją promptu 81,4% 🔵 [system card 4.6](https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf) - ale chińskie modele zbliżyły się na ułamki punktu. MiniMax M2.5 notuje 80,2%, dokładnie 0,6 pkt proc. za Opus 4.6 🟠 [morphllm](https://www.morphllm.com/best-open-source-coding-model-2026), DeepSeek-V4-Pro-Max 80,6% 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro), MiniMax M3 80,5% 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro), Qwen3.7 Max 80,4% 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro) i Kimi K2.6 80,2% 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro). Z primary sources potwierdzone niżej: MiniMax-M2 69,4% 🔵 [repo MiniMax-M2](https://github.com/a2s-ai/A2S_MiniMax-M2), Qwen3-Coder 480B/A35B 69,6% (scaffold OpenHands) 🔵 [arXiv 2512.23631](https://arxiv.org/pdf/2512.23631v1), MiniMax-M2.1 74,0% 🔵 [NVIDIA NIM](https://docs.api.nvidia.com/nim/reference/minimaxai-minimax-m2.1) oraz GLM-4.6 68% 🔵 [repo MiniMax-M2](https://github.com/a2s-ai/A2S_MiniMax-M2). Xiaomi MiMo-V2-Flash deklaruje wprost 73,4% 🔵 [HF MiMo-V2-Flash](https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash). Na trudniejszym SWE-bench Pro dystans rośnie i ujawnia, jak płytka bywa "produkcyjna" przewaga: Opus 4.6 spada do 53,4% (27-punktowa różnica vs Verified) 🟠 [digitalapplied](https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026), a najlepszym modelem open-weights jest GLM-5.2 z 62,1% 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro), przy czym Xiaomi MiMo-V2.5-Pro notuje 57,2% 🟠 [effloow](https://effloow.com/articles/xiaomi-mimo-v25-pro-open-source-coding-agent-guide-2026). Charakterystyczny jest spójny ~20-25-punktowy spadek Verified -> Pro u każdego modelu 🟠 [digitalapplied](https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026).

### Artificial Analysis Intelligence Index i LMArena

W zagregowanych indeksach jakości czołówkę nadal trzymają modele USA, ale chińskie depczą po piętach. Artificial Analysis Intelligence Index: GPT-5.5 60,24, Claude Opus 4.7 57,28, Gemini 3.1 Pro 57,18, a DeepSeek V4 Pro plasuje się na 8. miejscu z wynikiem 51,51 🟠 [nextomoro](https://nextomoro.com/deepseek-v4/). W "własnym" agregacie AA dla modeli coding MiniMax-M2 osiąga 61, DeepSeek-V3.2 57, a GLM-4.6 56 🔵 [repo MiniMax-M2](https://github.com/a2s-ai/A2S_MiniMax-M2). Na LMArena (ELO ludzkich preferencji) czołówkę dzielą Claude Opus 4.8 (~1510) i GPT-5.5 Pro (~1510) 🟠 [localaimaster](https://localaimaster.com/blog/lmarena-chatbot-arena-leaderboard), z Gemini 3.1 Pro Preview ~1505, a najlepszy chiński Qwen 3.7 Max ~1488 i DeepSeek V4.1 Pro ~1410 🟠 [localaimaster](https://localaimaster.com/blog/lmarena-chatbot-arena-leaderboard) - tu różnica jest wyraźniejsza (~20-100 ELO), co sugeruje, że w "ogólnej satysfakcji użytkownika" Zachód wciąż prowadzi, mimo parytetu benchmarkowego. Szerszy kontekst: według Stanford HAI AI Index różnica między modelem #1 a #10 spadła z 11,9% do 5,4% w rok, a czołową dwójkę dzieli już 0,7% 🟠 [kilo.ai](https://kilo.ai/open-source-models). Dla inwestora to istotny niuans: parytet na benchmarkach nie jest jeszcze parytetem preferencji użytkowników, więc zachodnie laby wciąż mają pole do obrony premii cenowej tam, gdzie liczy się ogólna satysfakcja, a nie pojedynczy wynik testu.

## Weryfikacja tezy "80-90% skuteczności"

Teza "chińskie modele osiągają 80-90% skuteczności frontier" jest prawdziwa, ale wymaga zastrzeżeń. Po pierwsze, przedział 80-90% realnie pojawia się na konkretnych benchmarkach w trybie thinking lub z narzędziami: LiveCodeBench (DeepSeek-R1-0528 84,36% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json), Qwen3-235B-A22B 80,38% 🔵 [LiveCodeBench JSON](https://livecodebench.github.io/performances_generation.json)), AIME (DeepSeek-R1-0528 87,5% 🔵 [DeepSeek updates](https://api-docs.deepseek.com/updates), Qwen3 85,7%/81,5% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388)), MMLU-Pro (DeepSeek-V3.2 85,0% 🔵 [arXiv DeepSeek](https://arxiv.org/abs/2501.12948)) oraz SWE-bench Verified (MiniMax M2.5 80,2%, o 0,6 pkt za Opus 4.6 🟠 [morphllm](https://www.morphllm.com/best-open-source-coding-model-2026)). Po drugie, to nie jest "średnia skuteczność modelu" - ten sam Qwen3-235B-A22B w trybie non-thinking spada na AIME'24 z 85,7% do 40,1% i na AIME'25 z 81,5% do 24,7% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388), a na LiveCodeBench v5 z 70,7% do 35,3% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388). Po trzecie, gap do frontier zależy od benchmarku: na MATH-500 i AIME jest praktycznie zerowy (parytet lub przewaga), na MMLU-Pro to 4-6 pkt, na SWE-bench Verified poniżej 1 pkt u najlepszych, ale na SWE-bench Pro chińska czołówka (GLM-5.2 62,1%) ustępuje GPT-5.4 xHigh (59,1%) - tu open-weights nawet prowadzi 🟠 [morphllm SWE-Pro](https://www.morphllm.com/swe-bench-pro). Wniosek: "80-90%" to wartości zadaniowe na wybranych benchmarkach w korzystnym trybie, a nie jedna mediana - i właśnie ta zależność od trybu i metodologii (np. AIME liczone jako średnia z 64 prób 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388)) napędza kontrowersje opisane niżej.

## Coding jako przyczółek komodytyzacji

Najważniejszy mechanizm przejęcia udziału to nie "ogólna inteligencja", lecz jeden konkretny workload: agentic coding. Programowanie wzrosło z ~11% wolumenu tokenów OpenRouter na początku 2025 do ponad 50% w ostatnich tygodniach (połowa 2026) 🔵 [arXiv 2601.10088](https://arxiv.org/html/2601.10088v1), a agentic workflows odpowiadają już za ponad połowę wszystkich tokenów wyjściowych platformy 🟠 [TechTimes](https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm). To workload skrajnie "output-heavy" i kontekstowo ciężki: średnia długość promptu wzrosła ~4x (z ~1,5K do >6K tokenów), a completion ~3x (z ~150 do 400) 🔵 [arXiv 2601.10088](https://arxiv.org/html/2601.10088v1), przy czym zadania programistyczne rutynowo przekraczają 20K tokenów wejścia 🔵 [arXiv 2601.10088](https://arxiv.org/html/2601.10088v1). Cały router urósł ~4x rok do roku - z ~5 bln tokenów/tydzień (kwiecień 2025) do ponad 20 bln (kwiecień 2026) 🟠 [digitalapplied](https://www.digitalapplied.com/blog/openrouter-rankings-april-2026-top-ai-models-by-data), a w maju 2026 ruch sięgnął 25 bln tokenów tygodniowo 🟠 [TechTimes](https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm).

W tym właśnie segmencie ekonomia decyduje. Anthropic długo dominował w wydatkach na coding - ponad 60% spendu programistycznego przez większość okresu obserwacji 🔵 [arXiv 2601.10088](https://arxiv.org/html/2601.10088v1) - a COO OpenRouter Chris Clark tłumaczył przejęcie udziału tym, że chińskie modele open-weight są "disproportionately heavy in agentic flows run by U.S. developers" 🟠 [TechTimes](https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm). Powód jest cenowy: MiniMax M2.5 osiągnął 80,2% na zadaniach inżynierii oprogramowania - niemal identycznie jak Claude Opus 4.6 (80,8%) - a kosztuje 0,30 USD vs 5,00 USD za 1M tokenów, czyli ~17x taniej 🟠 [tech-reader](https://www.tech-reader.blog/2026/05/tech-reader-ai-digest-for-fri-may-22.html). Qwen3-Coder 480B (0,22/1,00 USD) jest ponad 95% tańszy od Opus 4.6 (15/75 USD) 🟠 [morphllm](https://www.morphllm.com/best-open-source-coding-model-2026), a typowy bug-fix kosztuje 0,54 USD na Sonnet 4.6 vs 0,21 USD na DeepSeek V4 Pro 🟠 [morphllm costs](https://www.morphllm.com/ai-coding-costs). To realny nacisk na marże i pozycję narzędzi: Cursor osiągnął ~3 mld USD ARR (kwiecień 2026) 🟠 [gradually](https://www.gradually.ai/en/cursor-statistics/) przy wycenie 29,3 mld USD 🟠 [getpanto](https://www.getpanto.ai/blog/cursor-ai-statistics), ale jednocześnie wydawał podobno 650 mln USD rocznie na API Anthropic przy 500 mln USD przychodu 🟠 [buildmvpfast](https://www.buildmvpfast.com/blog/ai-saas-inference-cost-metrics-tracking-2026) - tańszy chiński model to dla takiej firmy bezpośrednia dźwignia marży.

## Udział chińskich modeli na OpenRouter

Trajektoria jest spektakularna, ale liczby zależą od źródła i definicji. Z negligowalnej bazy ~1,2% tygodniowego udziału pod koniec 2024 🔵 [OpenRouter](https://openrouter.ai/state-of-ai) chińskie modele open-weight przeszły do ~30% szczytu w niektórych tygodniach 2025 🔵 [OpenRouter](https://openrouter.ai/state-of-ai), przy średniej rocznej ~13,0% za okno listopad 2024 - listopad 2025 🔵 [OpenRouter](https://openrouter.ai/state-of-ai). Inne źródła pokazują kontynuację rajdu w 2026: ~35% (grudzień 2025), 45%+ (kwiecień 2026) 🟠 [digitalapplied](https://www.digitalapplied.com/blog/openrouter-rankings-april-2026-top-ai-models-by-data), aż po ~61% wszystkich tokenów konsumowanych na OpenRouter w maju 2026 według DataGravity 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover). W tygodniu 24 lutego 2026 chińskie modele miały ~61% wolumenu wśród top 10 (5,3 bln z 8,7 bln tokenów), a listę otwierał MiniMax M2.5 z 2,45 bln tokenów 🟠 [futunn](https://news.futunn.com/en/post/69120002/behind-the-surge-in-openrouter-token-usage-domestic-models-dominate).

Na poziomie pojedynczych dostawców (DataGravity, połowa 2026) DeepSeek z ~17,6% routowanych tokenów wyprzedza każdy lab z USA, plasując się powyżej Anthropic (~15,4%) 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover). Tabela wolumenów OpenRouter za rok (listopad 2024 - listopad 2025) potwierdza skalę: DeepSeek 14,37 bln tokenów, Qwen 5,59 bln, a Meta LLaMA tylko 3,96 bln 🔵 [OpenRouter](https://openrouter.ai/state-of-ai). Modele zamknięte (proprietary RoW) wciąż trzymały średnio 70% wolumenu w 2025 🔵 [OpenRouter](https://openrouter.ai/state-of-ai), a język angielski to 82,87% tokenów wobec 4,95% chińskiego uproszczonego 🔵 [OpenRouter](https://openrouter.ai/state-of-ai) - co przypomina, że OpenRouter mierzy głównie zachodni ruch deweloperski, a nie rynek chiński.

## Xiaomi MiMo - ukryty lider OpenRouter

Najmniej oczywisty bohater tej historii to producent smartfonów. Rodzina Xiaomi MiMo (rozwijana przez Xiaomi LLM-Core Team od kwietnia 2025; MiMo-7B 30 kwietnia 2025, MiMo-V2-Flash 309B/15B w grudniu 2025, MiMo-V2.5-Pro 1T/42B w kwietniu 2026) 🔵 [raport techniczny MiMo-7B](https://github.com/XiaomiMiMo/MiMo/blob/main/MiMo-7B-Technical-Report.pdf) niemal niezauważona weszła na szczyt OpenRouter. Według DataGravity to "single largest vendor" - same modele MiMo biorą ~21% routowanych tokenów i ~22% całego ruchu codingowego 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover), czyli przed DeepSeek (~17,6%). W rankingu modeli MiMo-V2-Pro był #1 z 4,65 bln tokenów/tydzień (kwiecień 2026) 🟠 [digitalapplied](https://www.digitalapplied.com/blog/openrouter-rankings-april-2026-top-ai-models-data). Napędza go ekonomia: MiMo-V2-Flash kosztuje 0,1/0,3 USD za 1M tokenów 🔵 [Xiaomi MiMo news](https://mimo.mi.com/docs/en-US/news/previous-news/news20251216) i deklaruje 73,4% na SWE-bench Verified 🔵 [HF MiMo-V2-Flash](https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash), a MiMo-V2.5-Pro (kontekst 1M, 0,435/0,87 USD) notuje 57,2% na SWE-bench Pro 🟠 [effloow](https://effloow.com/articles/xiaomi-mimo-v25-pro-open-source-coding-agent-guide-2026).

Sam udział MiMo bywa jednak podawany skrajnie różnie w zależności od okna i metodologii: 27,2% (styczeń 2026, ATOM) 🔵 [ATOM](https://arxiv.org/abs/2604.07190), ~21% (połowa 2026, DataGravity) 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover), 13% (kwiecień 2026, Codesota) 🟠 [Codesota](https://www.codesota.com/agentic/openrouter-trends), 8,6% (czerwiec 2026, top 10, OfficeChai) 🟠 [OfficeChai](https://officechai.com/ai/these-are-the-most-popular-ai-model-companies-on-openrouter-june-2026/). Te rozbieżności są przedmiotem osobnej kontrowersji niżej.

## Hugging Face: pobrania, trendy, baza fine-tunów

Jeśli OpenRouter mierzy ruch inferencyjny, Hugging Face mierzy adopcję wag - i tu chiński ekosystem stał się fundamentem. Po raz pierwszy udział Chin w rocznych pobraniach modeli przebił USA: 17,1% vs 15,7% (sierpień 2024 - sierpień 2025), przy czym sam DeepSeek + Qwen to 14% wszystkich pobrań w ostatnim roku 🔵 [Economies of Open Intelligence](https://arxiv.org/abs/2512.03073). Qwen stał się dominującą bazą open-source: rodzina przekroczyła 942,1 mln skumulowanych pobrań do marca 2026 (wyprzedzając Llama już we wrześniu 2025: 325,4 mln vs 323,7 mln) i niemal podwajając Llama (476,0 mln) 🟠 [ATOM](https://arxiv.org/abs/2604.07190). W lutym 2026 Qwen wygenerował 153,6 mln pobrań miesięcznie - ponad dwa razy więcej niż 71,2 mln ośmiu kolejnych dostawców razem 🟠 [ATOM](https://arxiv.org/abs/2604.07190). Najmocniejszy sygnał to baza pochodnych: udział Qwen w nowych fine-tunach i adaptacjach wzrósł z 1% (styczeń 2024) do 69% (luty 2026) 🟠 [ATOM](https://arxiv.org/abs/2604.07190), podczas gdy Meta/Llama spadła z 44% szczytu (sierpień 2024) do 11% 🟠 [ATOM](https://arxiv.org/abs/2604.07190); Qwen zrodził ponad 180 000 wersji pochodnych 🟠 [Xinhua](https://english.news.cn/20260113/004b0522f987475cbf83ffc3a8d009aa/c.html). Surowe API HF (dostęp 2026-06-30) potwierdza kierunek: organizacja Qwen to 458 modeli i 324 902 369 skumulowanych pobrań, podczas gdy meta-llama to 70 modeli i 34 814 837 pobrań 🔵 [HF API Qwen](https://huggingface.co/api/models?author=Qwen&limit=10000) / 🔵 [HF API Meta](https://huggingface.co/api/models?author=meta-llama&limit=10000). DeepSeek-R1 jest modelem #1 wg likes na HF (13 421 polubień) 🔵 [HF API likes](https://huggingface.co/api/models?sort=likes&limit=20), a pobrania modeli DeepSeek wzrosły o ponad 960% w 9 miesięcy (z 4 mln do ponad 86 mln) 🔵 [NIST CAISI](https://www.nist.gov/system/files/documents/2025/09/30/CAISI_Evaluation_of_DeepSeek_AI_Models.pdf). Dla inwestora baza pochodnych waży więcej niż pojedynczy wynik benchmarku: gdy Qwen staje się domyślnym fundamentem fine-tunów, narastają efekt sieciowy i koszt zmiany, których nie odwraca łatwo nawet mocniejszy model konkurencji.

## Narzędzia deweloperskie: chińskie modele w agentic coding

Komodytyzacja materializuje się przez ekosystem narzędzi. Na Ollama (lokalny deployment) chińskie modele dominują pobierania: deepseek-r1 88,8 mln pulls, qwen2.5 33,7 mln, qwen3 31,5 mln, qwen2.5-coder 17,7 mln, qwen3-coder 6,8 mln 🔵 [Ollama](https://ollama.com/library). Agentowe IDE i CLI są model-agnostic i pozwalają podłączyć tanie chińskie wagi przez OpenRouter/Ollama: Cline ma 64 048 gwiazdek GitHub 🔵 [GitHub Cline](https://api.github.com/repos/cline/cline), Aider 46 844 gwiazdek 🔵 [GitHub Aider](https://api.github.com/repos/Aider-AI/aider) i 267 775 pobrań PyPI 🟠 [pepy](https://pepy.tech/projects/aider), a Roo Code osiągnął ~3 mln instalacji 🟠 [thenewstack](https://thenewstack.io/roo-code-cloud-ides-ai-coding/). Na leaderboardzie Aider Polyglot chińskie modele wypadają konkurencyjnie kosztowo: DeepSeek-V3.2-Exp (Reasoner) 74,2% za 1,3 USD vs gpt-5 (high) 88,0% za 29,08 USD 🔵 [Aider](https://aider.chat/docs/leaderboards/). Cennikowo platformy inferencyjne dobijają sprawę: na Together AI MiniMax M3 to 0,30/1,20 USD, Qwen3.7-Plus 0,32/1,28 USD 🔵 [Together](https://www.together.ai/pricing), na SiliconFlow DeepSeek-V3.2 0,27/0,42 USD 🔵 [SiliconFlow](https://www.siliconflow.com/pricing), a DeepSeek V4 Flash na OpenRouter 0,09/0,18 USD 🔵 [OpenRouter DeepSeek](https://openrouter.ai/deepseek/deepseek-v4-flash). Poe daje dostęp do 100+ modeli od 4,99 USD/mies. 🟠 [Yahoo/Poe](https://finance.yahoo.com/news/quora-poe-releases-developer-api-170000752.html), a chiński ModelScope (Alibaba) urósł do 170K+ otwartych modeli i 25 mln deweloperów do kwietnia 2026 🟠 [ModelScope](https://baike.baidu.com/en/item/ModelScope/940785). Zastrzeżenie: producenci narzędzi (Cursor, Cline, Aider, Roo, Poe) nie publikują podziału ruchu na modele, więc bezpośredni "udział chińskich modeli w ruchu Cursor" pozostaje nieujawniony - dysponujemy wyłącznie proxy (wsparcie endpointów + trendy pobierania).


## Rycina 4

**Rycina 4. Udział chińskich modeli open-weight w wolumenie tokenów OpenRouter w czasie** (źródło: oprac. własne na podstawie OpenRouter State of AI, DataGravity, digitalapplied).

```mermaid
xychart-beta
    title "Udział chińskich modeli OSS na OpenRouter"
    x-axis ["kon. 2024", "2025 sr.", "2025 peak", "gru 2025", "kwi 2026", "maj 2026"]
    y-axis "% wolumenu tokenów" 0 --> 70
    bar [1.2, 13, 30, 35, 45, 61]
```

## Rycina 5

**Rycina 5. SWE-bench Verified: czołowe modele chińskie tuż za liderem USA (parytet)** (źródło: oprac. własne na podstawie system card Claude 4.6, morphllm, repozytoriów modeli).

```mermaid
xychart-beta
    title "SWE-bench Verified: parytet w codingu (%)"
    x-axis ["Claude O4.6", "DeepSeek V4P", "MiniMax M3", "Qwen3.7", "Kimi K2.6", "MiniMax M2.5"]
    y-axis "Pass (%)" 70 --> 85
    bar [80.84, 80.6, 80.5, 80.4, 80.2, 80.2]
```

## Rycina 6

**Rycina 6. Coding jako udział ruchu (tokenów) na OpenRouter** (źródło: oprac. własne na podstawie arXiv 2601.10088 i TechTimes).

```mermaid
xychart-beta
    title "Coding jako udział ruchu OpenRouter (%)"
    x-axis ["pocz. 2025", "pol. 2026"]
    y-axis "% tokenów" 0 --> 60
    bar [11, 50]
```

## Kontrowersje

**Sprzeczność udziałów OpenRouter: ~30% (2025) vs ~61-72% (2026)**

To kluczowa rozbieżność briefu. Strona "umiarkowana": OpenRouter State of AI 2025 (primary, okno listopad 2024 - listopad 2025) podaje średnią roczną chińskich OSS na ~13,0% tygodniowego wolumenu i szczyt blisko 30% w niektórych tygodniach 🔵 [OpenRouter](https://openrouter.ai/state-of-ai). Strona "dominacji": DataGravity (maj 2026) mówi o ~61% wszystkich tokenów 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover), ATOM Report o 72,7% udziału chińskich modeli w styczniu 2026 (wzrost z 2,8% w listopadzie 2024) 🔵 [ATOM](https://arxiv.org/abs/2604.07190), a Codesota o 52% w kwietniu 2026 🟠 [Codesota](https://www.codesota.com/agentic/openrouter-trends). Uzgodnienie: różnica wynika z (1) zakresu czasowego - ~13% to średnia całego 2025, a ~61-72% to punktowe odczyty z 2026, gdy trend już się rozpędził; (2) definicji "chińskich" - OpenRouter liczy wąsko "Chinese OSS" (open-weight), a DataGravity rozróżnia: ~56% dla "identified vendors" vs ~61% dla szerszej miary origin-based 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover); ATOM agreguje też dostawców API-only; (3) zakresu - "wśród top 10" (61% w tygodniu 24.02.2026 🟠 [futunn](https://news.futunn.com/en/post/69120002/behind-the-surge-in-openrouter-token-usage-domestic-models-dominate)) to inna podstawa niż "wszystkie modele". Liczby nie są sprzeczne - mierzą różne rzeczy w różnym czasie; uśrednianie ich byłoby błędem.

**Liczenie pobrań Hugging Face: 324,9 mln vs 700 mln vs 942,1 mln**

Dla rodziny Qwen krążą skrajnie różne liczby. Surowe API HF dla organizacji Qwen (2026-06-30) sumuje 324 902 369 pobrań 🔵 [HF API Qwen](https://huggingface.co/api/models?author=Qwen&limit=10000) (najbliższa "324,9 mln" z briefu; uwaga - ATOM podaje 325,4 mln dla Qwen we wrześniu 2025, gdy wyprzedził Llama 🔵 [ATOM](https://arxiv.org/abs/2604.07190)). Alibaba/Xinhua mówi o 700 mln pobrań do stycznia 2026 🟠 [Xinhua](https://english.news.cn/20260113/004b0522f987475cbf83ffc3a8d009aa/c.html). ATOM Report podaje 942,1 mln do marca 2026 🔵 [ATOM](https://arxiv.org/abs/2604.07190). Badanie Harvard-Yenching liczy 444 410 288 pobrań dla 333 modeli Qwen na 4 sierpnia 2025 🟠 [Harvard-Yenching](https://www.harvard-yenching.org/wp-content/uploads/2025/08/Asei-ITO-and-Kota-Takaguchi_Exporting-Ideologies-via-AI.pdf). Uzgodnienie: różnice wynikają z (1) daty (sierpień 2025 -> marzec 2026 to miesiące dynamicznego wzrostu); (2) zakresu repozytoriów (cała organizacja vs wybrane rodziny vs 333 modele); (3) metodologii - HF definiuje "download" jako każde żądanie HTTP do endpointu plików 🔵 [ATOM](https://arxiv.org/abs/2604.07190), podczas gdy Economies of Open Intelligence deduplikuje do jednego pobrania na użytkownika dziennie i odfiltrowuje modele <200 pobrań 🔵 [Economies of Open Intelligence](https://arxiv.org/abs/2512.03073). Sam ATOM ostrzega, że "download counts do not equate to active usage" (CI/CD, boty, repeated pulls zawyżają liczby) 🔵 [ATOM](https://arxiv.org/abs/2604.07190).

**Benchmark gaming / contamination vs realna skuteczność produkcyjna**

Strona sceptyczna: rosnąca literatura wskazuje, że popularne benchmarki (MMLU, HumanEval, AIME) są nasycone i kontaminowane - badanie "The Capability Frontier" szacuje, że standardowe benchmarki "missują" ~82% realnej wydajności modeli 🔵 [arXiv 2606.26836](https://arxiv.org/html/2606.26836v1). Dodatkowo udział pobrań modeli ujawniających dane treningowe spadł z 79,3% (2022) do 39% (2025) 🔵 [Economies of Open Intelligence](https://arxiv.org/abs/2512.03073), co utrudnia weryfikację kontaminacji. Strona "realnej skuteczności": istnieją benchmarki trudne do ogrania, bo oparte na świeżych, prawdziwych zadaniach - SWE-bench Verified i Pro czy LiveCodeBench (rotujące zadania) - i tam chińskie modele również są blisko czołówki (MiniMax M2.5 80,2% Verified, 0,6 pkt za Opus 4.6 🟠 [morphllm](https://www.morphllm.com/best-open-source-coding-model-2026)), a spójny ~20-25-punktowy spadek Verified -> Pro dotyczy wszystkich modeli równo 🟠 [digitalapplied](https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026) - co sugeruje, że ranking jest miarodajny, nawet jeśli wartości bezwzględne są zawyżone.

**Czy "80-90%" to średnia, mediana czy cherry-picking po benchmarku**

Strona "cherry-picking": liczby 80-90% pojawiają się selektywnie, głównie na wybranych benchmarkach kodowania i matematyki w trybie thinking lub z narzędziami; ten sam model w trybie non-thinking spada do 24-40% (Qwen3 AIME'25: 81,5% -> 24,7% 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388)), a AIME bywa liczone jako średnia z 64 prób 🔵 [arXiv Qwen3](https://arxiv.org/pdf/2505.09388), zaś o4-mini osiąga 99,5% pass@1 dopiero z interpreterem Pythona 🔵 [OpenAI](https://openai.com/index/introducing-o3-and-o4-mini/). Strona "to jednak realna skuteczność": w trybach domyślnie używanych produkcyjnie (thinking, z narzędziami - bo tak działają agenty codingowe) chińskie modele faktycznie utrzymują 80%+ na zadaniach o znaczeniu biznesowym, a różnica do najlepszych Claude/GPT jest jednocyfrowa lub zerowa. Wniosek pośredni: nie istnieje jedna "średnia skuteczność modelu" - jest funkcją benchmarku, trybu, liczby prób i dostępności narzędzi, więc poprawne sformułowanie to "80-90% na konkretnych zadaniach w trybie thinking", nie "80-90% ogółem".

**Czy OpenRouter / Hugging Face reprezentują cały rynek**

Strona "to nie cały rynek": OpenRouter odzwierciedla głównie deweloperski ruch API, a first-party (ChatGPT, Gemini, Doubao, Claude.ai) jest znacznie większy, ale niepubliczny - sam DataGravity zastrzega, że "routed inference is not the whole market... first-party consumer traffic dwarfs the router" 🟠 [DataGravity](https://www.datagravity.dev/p/chinas-open-weight-takeover); modele zamknięte wciąż trzymały ~70% wolumenu OpenRouter w 2025 🔵 [OpenRouter](https://openrouter.ai/state-of-ai), a proprietary Western models ~70% globalnego API share w połowie 2025 🟠 [TechTimes](https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm). Ponadto token share jest zaszumiony botami i testami, a HF "download" liczy każde żądanie HTTP (CI/CD, boty) 🔵 [ATOM](https://arxiv.org/abs/2604.07190). Strona "to jednak miarodajne proxy": OpenRouter to największy neutralny router (100+ bln tokenów analizowanych w badaniu) 🔵 [OpenRouter](https://openrouter.ai/state-of-ai), 47% jego użytkowników to Amerykanie 🟠 [tech-reader](https://www.tech-reader.blog/2026/05/tech-reader-ai-digest-for-fri-may-22.html) - więc nawet na zachodnim, deweloperskim rynku (gdzie spodziewalibyśmy się przewagi USA) chińskie modele przejęły większość codingu, co czyni sygnał tym mocniejszym, mimo że nie obejmuje enterprise i first-party.

## Źródła

- 🔵 [OpenRouter State of AI 2025](https://openrouter.ai/state-of-ai) - udziały token share chińskich OSS, średnia ~13%/szczyt ~30%, wolumeny DeepSeek/Qwen/Llama, języki.
- 🔵 [arXiv 2601.10088 (OpenRouter 100T study)](https://arxiv.org/html/2601.10088v1) - coding 11% -> >50%, długości promptów, udział Anthropic w codingu.
- 🔵 [ATOM Report / Interconnects (arXiv 2604.07190)](https://arxiv.org/abs/2604.07190) - pobrania Qwen 942,1 mln, fine-tunes 69%, udział chińskich modeli 72,7%, Xiaomi 27,2%.
- 🔵 [Economies of Open Intelligence (arXiv 2512.03073)](https://arxiv.org/abs/2512.03073) - 2,2 mld pobrań, udział Chin 17,1% vs USA 15,7%, metodologia deduplikacji.
- 🔵 [Qwen3 Technical Report (arXiv 2505.09388)](https://arxiv.org/pdf/2505.09388) - MMLU-Redux, AIME, MATH-500, LiveCodeBench thinking vs non-thinking.
- 🔵 [DeepSeek-R1 paper (arXiv 2501.12948)](https://arxiv.org/abs/2501.12948) i [DeepSeek API updates](https://api-docs.deepseek.com/updates) - AIME, MATH-500, MMLU-Pro, SWE-bench.
- 🔵 [LiveCodeBench raw JSON](https://livecodebench.github.io/performances_generation.json) i [SWE-bench leaderboard](https://www.swebench.com/) - twarde rankingi coding.
- 🔵 [Claude Opus 4.6 system card](https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf), [Claude 4](https://www.anthropic.com/news/claude-4), [OpenAI o3/o4-mini](https://openai.com/index/introducing-o3-and-o4-mini/) - frontier USA.
- 🔵 [HF API Qwen](https://huggingface.co/api/models?author=Qwen&limit=10000) / [HF API Meta](https://huggingface.co/api/models?author=meta-llama&limit=10000) / [HF API likes](https://huggingface.co/api/models?sort=likes&limit=20) - surowe pobrania/likes.
- 🔵 [Ollama library](https://ollama.com/library), [Together](https://www.together.ai/pricing), [SiliconFlow](https://www.siliconflow.com/pricing), [Fireworks](https://docs.fireworks.ai/serverless/pricing) - pulls i ceny tanich modeli.
- 🔵 [Raport techniczny MiMo-7B](https://github.com/XiaomiMiMo/MiMo/blob/main/MiMo-7B-Technical-Report.pdf), [Xiaomi MiMo news](https://mimo.mi.com/docs/en-US/news/previous-news/news20251216), [HF MiMo-V2-Flash](https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash) - dane Xiaomi MiMo.
- 🔵 [repo A2S_MiniMax-M2](https://github.com/a2s-ai/A2S_MiniMax-M2), [arXiv 2512.23631](https://arxiv.org/pdf/2512.23631v1), [NVIDIA NIM MiniMax-M2.1](https://docs.api.nvidia.com/nim/reference/minimaxai-minimax-m2.1) - SWE-bench coding primary.
- 🔵 [NIST CAISI DeepSeek](https://www.nist.gov/system/files/documents/2025/09/30/CAISI_Evaluation_of_DeepSeek_AI_Models.pdf), [arXiv 2606.26836 Capability Frontier](https://arxiv.org/html/2606.26836v1) - wzrost pobrań, contamination.
- 🟠 [DataGravity - China's open-weight takeover](https://www.datagravity.dev/p/chinas-open-weight-takeover) - ~61% tokenów, MiMo ~21%, DeepSeek ~17,6%, zastrzeżenia metodologii.
- 🟠 [morphllm best-open-source](https://www.morphllm.com/best-open-source-coding-model-2026) / [SWE-bench Pro](https://www.morphllm.com/swe-bench-pro) / [coding costs](https://www.morphllm.com/ai-coding-costs) - porównania cen i SWE-bench.
- 🟠 [digitalapplied (rankings/benchmark guide)](https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026), [TechTimes](https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm), [futunn](https://news.futunn.com/en/post/69120002/behind-the-surge-in-openrouter-token-usage-domestic-models-dominate) - trendy udziału i ruchu.
- 🟠 [MDPI benchmarks](https://www.mdpi.com/2504-4990/8/6/141), [localaimaster LMArena](https://localaimaster.com/blog/lmarena-chatbot-arena-leaderboard), [nextomoro](https://nextomoro.com/deepseek-v4/), [kilo.ai](https://kilo.ai/open-source-models) - MMLU-Pro, GPQA, ELO, AA Index.
- 🟠 [Xinhua Qwen 700M](https://english.news.cn/20260113/004b0522f987475cbf83ffc3a8d009aa/c.html), [Harvard-Yenching](https://www.harvard-yenching.org/wp-content/uploads/2025/08/Asei-ITO-and-Kota-Takaguchi_Exporting-Ideologies-via-AI.pdf), [Codesota](https://www.codesota.com/agentic/openrouter-trends), [OfficeChai](https://officechai.com/ai/these-are-the-most-popular-ai-model-companies-on-openrouter-june-2026/) - alternatywne liczenia pobrań/udziałów.

## Dane źródłowe

- `93,7%` | https://arxiv.org/pdf/2505.09388 | primary | "Gemini2.5-Pro ... MMLU-Redux ... 93.7"
- `92,9%` | https://arxiv.org/pdf/2505.09388 | primary | "DeepSeek-R1 ... MMLU-Redux ... 92.9"
- `92,7%` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... MMLU-Redux ... 92.7"
- `92,8%` | https://arxiv.org/pdf/2505.09388 | primary | "OpenAI-o1 ... MMLU-Redux ... 92.8"
- `91,2% MMLU-Pro` | https://www.mdpi.com/2504-4990/8/6/141 | secondary | "Gemini 3.1 Pro | MMLU-Pro | 91.2"
- `89,1% MMLU-Pro` | https://www.mdpi.com/2504-4990/8/6/141 | secondary | "Claude Opus 4.6 | MMLU-Pro | 89.1"
- `87,5% MMLU-Pro` | https://www.mdpi.com/2504-4990/8/6/141 | secondary | "GPT-5.4 | MMLU-Pro | 87.5"
- `85,0% MMLU-Pro` | https://arxiv.org/abs/2501.12948 | primary | "DeepSeek-V3.2 ... MMLU-Pro ... 85.0"
- `89,3% GPQA Diamond` | https://www.mdpi.com/2504-4990/8/6/141 | secondary | "Qwen 3.5 | GPQA Diamond | 89.3 | thinking mode"
- `80,2% GPQA Diamond` | https://arxiv.org/pdf/2503.17604 | primary | "Grok 3(thinking) ... 0.802"
- `78,2% GPQA Diamond` | https://arxiv.org/pdf/2503.17604 | primary | "Claude 3.7(thinking) ... 0.782"
- `75,7% GPQA Diamond` | https://arxiv.org/pdf/2503.17604 | primary | "GPT-o1(OpenAI,2024) ... 0.757"
- `71,5% GPQA Diamond` | https://arxiv.org/pdf/2503.17604 | primary | "DeepSeek-R1(Guo et al.,2025) ... 0.715"
- `100% AIME 2025 (z Python)` | https://www.anthropic.com/claude-opus-4-5-system-card | primary | "and 100% with access to python tools"
- `99,79% AIME 2025 (bez narzędzi)` | https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf | primary | "Claude Opus 4.6 achieved a score of 99.79% without tools"
- `99,5% AIME 2025 pass@1 (z Python)` | https://openai.com/index/introducing-o3-and-o4-mini/ | primary | "o4-mini achieves 99.5% pass@1 (100% consensus@8) on AIME 2025 when given access to a Python interpreter"
- `87,5% AIME 2025` | https://api-docs.deepseek.com/updates | primary | "AIME 2025: 70.0 -> 87.5 (+17.5)"
- `85,7% AIME'24` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... AIME'24 ... 85.7"
- `81,5% AIME'25` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... AIME'25 ... 81.5"
- `40,1% AIME'24 (non-thinking)` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... AIME'24 ... 40.1 - Table 12"
- `24,7% AIME'25 (non-thinking)` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... AIME'25 ... 24.7 - Table 12"
- `64 prób na pytanie AIME` | https://arxiv.org/pdf/2505.09388 | primary | "For each question, we sample 64 times and take the average accuracy as the final score"
- `98,0% MATH-500` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... MATH-500 ... 98.0"
- `97,3% MATH-500` | https://arxiv.org/abs/2501.12948 | primary | "On MATH-500, it attains an impressive score of 97.3%"
- `97,0% MATH-500` | https://alhertech.com/en/ai-comparison/o4-mini-vs-o3 | secondary | "MATH-500 | 97.0% | OpenAI o3"
- `87,30% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "O4-Mini (High) | 1055 | 87.30%"
- `84,74% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "O3 (High) | 1055 | 84.74%"
- `84,36% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "DeepSeek-R1-0528 | 1055 | 84.36%"
- `80,38% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "Qwen3-235B-A22B | 1055 | 80.38%"
- `70,43% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "Claude-Opus-4 (Thinking) | 1055 | 70.43%"
- `68,53% LiveCodeBench Pass@1` | https://livecodebench.github.io/performances_generation.json | primary | "Claude-Sonnet-4 (Thinking) | 1055 | 68.53%"
- `70,7% / 35,3% LiveCodeBench v5 (thinking/non-thinking)` | https://arxiv.org/pdf/2505.09388 | primary | "Qwen3-235B-A22B ... LiveCodeBench v5 ... 70.7 / ... 35.3"
- `81,4% SWE-bench Verified (z modyfikacją promptu)` | https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf | primary | "we found that the following prompt modification resulted in a score of 81.4%"
- `80,84% SWE-bench Verified` | https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf | primary | "Claude Opus 4.6 achieves 80.84% on SWE-bench Verified"
- `80,2% SWE-bench Verified (MiniMax M2.5)` | https://www.morphllm.com/best-open-source-coding-model-2026 | secondary | "MiniMax M2.5 leads SWE-bench Verified at 80.2%"
- `0,6 pkt proc. (M2.5 vs Opus 4.6)` | https://www.morphllm.com/best-open-source-coding-model-2026 | secondary | "MiniMax M2.5 at 80.2% is 0.6 points behind Claude Opus 4.6 (80.8%)"
- `69,4% SWE-bench Verified (MiniMax-M2)` | https://github.com/a2s-ai/A2S_MiniMax-M2 | primary | "MiniMax-M2... SWE-bench Verified 69.4"
- `68% SWE-bench Verified (GLM-4.6)` | https://github.com/a2s-ai/A2S_MiniMax-M2 | primary | "GLM-4.6... SWE-bench Verified 68"
- `69,6% SWE-bench Verified (Qwen3-Coder 480B, OpenHands)` | https://arxiv.org/pdf/2512.23631v1 | primary | "Qwen3-Coder 400B/A35B Instruct... OpenHands 69.6"
- `74,0% SWE-bench Verified (MiniMax-M2.1)` | https://docs.api.nvidia.com/nim/reference/minimaxai-minimax-m2.1 | primary | "MiniMax-M2.1 achieves 74.0% on SWE-bench Verified"
- `73,4% SWE-bench Verified (MiMo-V2-Flash)` | https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash | primary | "SWE-Bench Verified: 73.4"
- `53,4% SWE-bench Pro (Opus 4.6)` | https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026 | secondary | "Opus 4.6 posts 80.8% on Verified and 53.4% on Pro - a 27-point spread"
- `62,1% SWE-bench Pro (GLM-5.2, najlepszy open-weights)` | https://www.morphllm.com/swe-bench-pro | secondary | "GLM-5.2 is the best open-weights model on SWE-bench Pro at 62.1%"
- `59,1% SWE-bench Pro (GPT-5.4 xHigh)` | https://www.morphllm.com/swe-bench-pro | secondary | "GPT-5.4 (xHigh) leads at 59.1%"
- `57,2% SWE-bench Pro (MiMo-V2.5-Pro)` | https://effloow.com/articles/xiaomi-mimo-v25-pro-open-source-coding-agent-guide-2026 | secondary | "It scores 57.2% on SWE-bench Pro"
- `~20-25 pkt proc. (różnica Verified-Pro)` | https://www.digitalapplied.com/blog/swe-bench-terminal-bench-benchmark-guide-2026 | secondary | "the consistent ~20-25 point gap between scores on SWE-Bench Verified and SWE-Bench Pro across every model"
- `60,24 AA Index (GPT-5.5)` | https://nextomoro.com/deepseek-v4/ | secondary | "GPT-5.5 scores 60.24"
- `51,51 AA Index (DeepSeek V4 Pro, rank 8)` | https://nextomoro.com/deepseek-v4/ | secondary | "places V4 Pro at rank 8 with a composite score of 51.51"
- `61 AA Intelligence (MiniMax-M2)` | https://github.com/a2s-ai/A2S_MiniMax-M2 | primary | "AA Intelligence... MiniMax-M2 61"
- `~1510 ELO (Claude Opus 4.8 / GPT-5.5 Pro)` | https://localaimaster.com/blog/lmarena-chatbot-arena-leaderboard | secondary | "Claude Opus 4.8 (Anthropic, ~1510 ELO)... GPT-5.5 Pro (OpenAI, ~1510)"
- `~1488 ELO (Qwen 3.7 Max)` | https://localaimaster.com/blog/lmarena-chatbot-arena-leaderboard | secondary | "Qwen 3.7 Max (Alibaba, ~1488)"
- `5,4% / 0,7% (różnica #1-#10 / #1-#2)` | https://kilo.ai/open-source-models | secondary | "The gap between top and 10th-ranked models fell from 11.9% to just 5.4%... separated by just 0.7%"
- `11% -> >50% (coding na OpenRouter)` | https://arxiv.org/html/2601.10088v1 | primary | "programming queries accounted for roughly 11% of total token volume in early 2025 and exceeded 50% in recent weeks"
- `>50% output tokens (agentic)` | https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm | secondary | "agentic workflows now account for more than half of all output tokens on the platform"
- `~4x / ~3x (prompt / completion)` | https://arxiv.org/html/2601.10088v1 | primary | "Average prompt tokens... fourfold from around 1.5K to over 6K... completions have nearly tripled from about 150 to 400 tokens"
- `>60% (udział Anthropic w coding spend)` | https://arxiv.org/html/2601.10088v1 | primary | "Anthropic's Claude series... accounting for more than 60% of programming-related spend for most of the observed period"
- `25T tokenów/tydzień (maj 2026)` | https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm | secondary | "weekly traffic on its platform had reached 25 trillion tokens"
- `~17x taniej (M2.5 vs Opus 4.6)` | https://www.tech-reader.blog/2026/05/tech-reader-ai-digest-for-fri-may-22.html | secondary | "costs $0.30 per million tokens versus $5.00. That's approximately 17 times cheaper"
- `95%+ taniej (Qwen3-Coder 480B vs Opus 4.6)` | https://www.morphllm.com/best-open-source-coding-model-2026 | secondary | "That is 95%+ cheaper than Claude Opus 4.6"
- `$0,54 vs $0,21 (bug-fix Sonnet 4.6 vs DeepSeek V4 Pro)` | https://www.morphllm.com/ai-coding-costs | secondary | "a bug fix computes to $0.54 on Sonnet 4.6... The same feature is $0.21 on DeepSeek V4 Pro"
- `1,2% (chińskie OSS, koniec 2024)` | https://openrouter.ai/state-of-ai | primary | "Starting from a negligible base in late 2024 (weekly share as low as 1.2%)"
- `~30% szczyt (chińskie OSS, 2025)` | https://openrouter.ai/state-of-ai | primary | "reaching nearly 30% of total usage among all models in some weeks"
- `13,0% średnia roczna (chińskie OSS, 2025)` | https://openrouter.ai/state-of-ai | primary | "they averaged approximately 13.0% of weekly token volume"
- `~61% tokenów (maj 2026)` | https://www.datagravity.dev/p/chinas-open-weight-takeover | secondary | "By May 2026, Chinese open-weight models were ~61% of all tokens consumed on OpenRouter"
- `~56% (identified vendors)` | https://www.datagravity.dev/p/chinas-open-weight-takeover | secondary | "counting only identified vendors puts the Chinese share near 56%, while the broader origin-based measure... reaches ~61%"
- `72,7% (styczeń 2026, ATOM)` | https://arxiv.org/abs/2604.07190 | primary | "Chinese models' token share rose from 2.8% to over 70%... reaching 72.7% by January 2026"
- `61% top 10 (tydzień 24.02.2026)` | https://news.futunn.com/en/post/69120002/behind-the-surge-in-openrouter-token-usage-domestic-models-dominate | secondary | "domestic models accounting for 5.3 trillion, or 61%"
- `~17,6% DeepSeek / ~15,4% Anthropic` | https://www.datagravity.dev/p/chinas-open-weight-takeover | secondary | "DeepSeek at ~17.6% outranks every U.S. lab, sitting above Anthropic's 15.4%"
- `14,37 / 5,59 / 3,96 bln tokenów (DeepSeek/Qwen/Llama)` | https://openrouter.ai/state-of-ai | primary | "DeepSeek ... 14.37 ... Qwen ... 5.59 ... Meta LLaMA ... 3.96"
- `70% (proprietary RoW, 2025)` | https://openrouter.ai/state-of-ai | primary | "proprietary RoW models retained the largest share (70% on average)"
- `~21% routed / ~22% coding (Xiaomi MiMo)` | https://www.datagravity.dev/p/chinas-open-weight-takeover | secondary | "MiMo models alone take ~21% of routed tokens and ~22% of all coding traffic"
- `27,2% Xiaomi (styczeń 2026)` | https://arxiv.org/abs/2604.07190 | primary | "replaced by DeepSeek (31.1%) and Xiaomi (27.2%) by January 2026"
- `4,65T tokenów/tydzień (MiMo-V2-Pro, kwiecień 2026)` | https://www.digitalapplied.com/blog/openrouter-rankings-april-2026-top-ai-models-data | secondary | "#1 - Most Used Model: MiMo-V2-Pro, 4.65T tokens/week - Xiaomi"
- `8,6% Xiaomi (czerwiec 2026, top 10)` | https://officechai.com/ai/these-are-the-most-popular-ai-model-companies-on-openrouter-june-2026/ | secondary | "Its 8.6% share, nearly identical to OpenAI's"
- `$0,1 / $0,3 (MiMo-V2-Flash)` | https://mimo.mi.com/docs/en-US/news/previous-news/news20251216 | primary | "The API pricing for mimo-v2-flash is $0.1 per million input tokens and $0.3 per million output tokens"
- `$0,435 / $0,87 (MiMo-V2.5-Pro)` | https://openrouter.ai/xiaomi/mimo-v2.5-pro | primary | "Price $0.435 / $0.87 per"
- `17,1% Chiny vs 15,7% USA (pobrania HF, rok)` | https://arxiv.org/abs/2512.03073 | primary | "China's share of downloads surged to 17.1% in the recent year... The USA's share fell to 15.8%"
- `942,1 mln pobrań Qwen (marzec 2026)` | https://arxiv.org/abs/2604.07190 | primary | "by March 2026 reached 942.1M"
- `325,4 vs 323,7 mln (Qwen vs Llama, wrzesień 2025)` | https://arxiv.org/abs/2604.07190 | primary | "Qwen surpassed Llama in cumulative downloads in September 2025 (325.4M vs. 323.7M)"
- `476,0 mln pobrań Llama (marzec 2026)` | https://arxiv.org/abs/2604.07190 | primary | "nearly doubling the downloads of the Llama models (476.0M)"
- `700 mln pobrań Qwen (styczeń 2026)` | https://english.news.cn/20260113/004b0522f987475cbf83ffc3a8d009aa/c.html | primary | "Qwen family... have recorded 700 million downloads on the Hugging Face... as of this month"
- `444 410 288 pobrań (333 modele Qwen, sierpień 2025)` | https://www.harvard-yenching.org/wp-content/uploads/2025/08/Asei-ITO-and-Kota-Takaguchi_Exporting-Ideologies-via-AI.pdf | secondary | "Aggregated Statistics of 333 Qwen Models... Total number of download: 444,410,288"
- `153,6 mln pobrań/mies. Qwen (luty 2026)` | https://arxiv.org/abs/2604.07190 | primary | "Qwen alone generated 153.6M monthly downloads - more than double the combined 71.2M"
- `69% (udział Qwen w nowych fine-tunach, luty 2026)` | https://arxiv.org/abs/2604.07190 | primary | "Qwen's share of new fine-tunes and adaptations rose from 1% in January 2024 to 69% by February 2026"
- `44% -> 11% (Meta/Llama fine-tunes)` | https://arxiv.org/abs/2604.07190 | primary | "Meta's peaked at 44% in August 2024 before falling to 11%"
- `>180 000 pochodnych Qwen` | https://english.news.cn/20260113/004b0522f987475cbf83ffc3a8d009aa/c.html | secondary | "spawned more than 180,000 derivative versions"
- `458 modeli / 324 902 369 pobrań (org Qwen)` | https://huggingface.co/api/models?author=Qwen&limit=10000 | primary | "Suma pola downloads z API HF dla 458 modeli Qwen"
- `70 modeli / 34 814 837 pobrań (org meta-llama)` | https://huggingface.co/api/models?author=meta-llama&limit=10000 | primary | "Suma pola downloads z API HF dla 70 modeli meta-llama"
- `13 421 likes (DeepSeek-R1, #1 na HF)` | https://huggingface.co/api/models?sort=likes&limit=20 | primary | "deepseek-ai/DeepSeek-R1, likes: 13421"
- `960% / 86 mln (wzrost pobrań DeepSeek)` | https://www.nist.gov/system/files/documents/2025/09/30/CAISI_Evaluation_of_DeepSeek_AI_Models.pdf | primary | "downloads... have grown by over 960%... increased from 4 million to over 86 million"
- `88,8 mln pulls (deepseek-r1, Ollama)` | https://ollama.com/library | primary | "deepseek-r1 ... 88.8M Pulls"
- `33,7 mln / 31,5 mln pulls (qwen2.5 / qwen3)` | https://ollama.com/library | primary | "qwen2.5 ... 33.7M Pulls ... qwen3 ... 31.5M Pulls"
- `74,2% Aider Polyglot za $1,3 (DeepSeek-V3.2-Exp Reasoner)` | https://aider.chat/docs/leaderboards/ | primary | "DeepSeek-V3.2-Exp (Reasoner) | 74.2% | $1.3"
- `88,0% Aider Polyglot za $29,08 (gpt-5 high)` | https://aider.chat/docs/leaderboards/ | primary | "gpt-5 (high) | 88.0% | $29.08"
- `64 048 gwiazdek GitHub (Cline)` | https://api.github.com/repos/cline/cline | primary | "stargazers_count: 64048"
- `46 844 gwiazdek GitHub (Aider)` | https://api.github.com/repos/Aider-AI/aider | primary | "stargazers_count: 46844"
- `~3 mln instalacji (Roo Code)` | https://thenewstack.io/roo-code-cloud-ides-ai-coding/ | secondary | "reaching around 3 million installs"
- `170K+ modeli / 25 mln deweloperów (ModelScope, kwiecień 2026)` | https://baike.baidu.com/en/item/ModelScope/940785 | secondary | "aggregated over 170,000 open-source models... serving 25 million developers worldwide"
- `$0,09 / $0,18 (DeepSeek V4 Flash, OpenRouter)` | https://openrouter.ai/deepseek/deepseek-v4-flash | primary | "$0.09 per million input tokens... $0.18 per million output tokens"
- `$15/$75 (Claude Opus 4)` | https://www.anthropic.com/news/claude-4 | primary | "Opus 4 at $15/$75 per million tokens (input/output)"
- `$3 mld ARR Cursor (kwiecień 2026)` | https://www.gradually.ai/en/cursor-statistics/ | secondary | "fastest-growing SaaS company in history with $3B ARR (April 2026)"
- `$650M API Anthropic vs $500M przychodu (Cursor)` | https://www.buildmvpfast.com/blog/ai-saas-inference-cost-metrics-tracking-2026 | secondary | "Cursor reportedly spent $650 million annually on Anthropic API calls while generating $500 million in revenue"
- `82% (benchmarks miss model performance)` | https://arxiv.org/html/2606.26836v1 | primary | "Benchmarks Miss 82% of Model Performance"
- `79,3% -> 39% (pobrania modeli ujawniających dane treningowe)` | https://arxiv.org/abs/2512.03073 | primary | "the proportion of downloads for models disclosing available training data falling from 79.3% (2022) to just 39% (2025)"
- `definicja HF download` | https://arxiv.org/abs/2604.07190 | primary | "A 'download' is defined as any HTTP request to the model file hosting endpoint, including programmatic access"
- `deduplikacja Economies of Open Intelligence` | https://arxiv.org/abs/2512.03073 | primary | "We only count one unique download per user per day, and filter out models with <200 total downloads"
- `download != active usage` | https://arxiv.org/abs/2604.07190 | primary | "download counts do not equate to active usage, as automated CI/CD pipelines, bots, and repeated pulls inflate total downloads numbers"
- `routed inference != cały rynek` | https://www.datagravity.dev/p/chinas-open-weight-takeover | secondary | "routed inference is not the whole market. First-party consumer traffic... dwarfs the router"
- `~70% globalny API share (proprietary Western, połowa 2025)` | https://www.techtimes.com/articles/317352/20260529/chinese-ai-models-lead-openrouter-traffic-coding-gains-come-china-data-risk.htm | secondary | "proprietary Western models still holding approximately 70 percent of total global API share"
- `47% użytkowników OpenRouter z USA` | https://www.tech-reader.blog/2026/05/tech-reader-ai-digest-for-fri-may-22.html | secondary | "47% of OpenRouter's users are American"
- `82,87% / 4,95% (angielski / chiński uproszczony, tokeny)` | https://openrouter.ai/state-of-ai | primary | "English... 82.87... Simplified Chinese alone accounts for nearly 5% of global tokens"
- `55,4 AIME 2025 (MiMo-7B-RL)` | https://github.com/XiaomiMiMo/MiMo/blob/main/MiMo-7B-Technical-Report.pdf | primary | "It scores 55.4 on AIME 2025, exceeding o1-mini by 4.7 points"
- `1T / 42B (MiMo-V2.5-Pro)` | https://platform.xiaomimimo.com/#/docs/news/news20251216 | primary | "1T total params | 42B active | 1M context"


