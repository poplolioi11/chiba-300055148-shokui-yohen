# 《食醫要編》（館目《食醫要論》，元政，文政七年刊，千葉大學附屬圖書館亥鼻分館，國書 300055148） / Shokui yōhen (Shokui yōron) — Food and Medicine in Edo Japan, 1824

元政《食醫要編》按水、穀、菜、果、味等類別編排日常飲食，記述舊時如何理解食物與健康的關係。千葉大學藏文政七年（1824）京都刊本在漢字品名旁刻有日語讀音，目錄和正文可對照查閱，適合研究江戶時代飲食文化、本草知識和食物名稱的變化。

全冊 57 幅均有圖源定位，提供含小字的逐欄本和移除行間訓點的漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

Shokui yōhen, attributed to Gensei, classifies water, grains, vegetables, fruits and seasonings and describes their place in historical ideas of diet and health. The 1824 Kyoto edition held by Chiba University pairs food names in Chinese characters with Japanese reading glosses. Its contents and entries support research on food terminology, materia medica and everyday diet in Edo Japan.

The dataset maps all 57 frames to the scans, with a marked transcription and a separate reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25424760) · [系列 DOI](https://doi.org/10.5281/zenodo.25423227) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055148) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055148/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055148-shokui-yohen)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 2 幅是題籤，第 3 幅左面起敘，第 7 幅左面至第 10 幅為目錄。目錄依上、中、下三層，每層從右讀起，類名和品名分項。
- 第 11 幅左面起正文，第 53 幅左面起再刻跋，第 55 幅為藏板與刊記。第 56 幅拍的是同一葉掀角後的樣子，附記差異，不重抄。
- 逐欄本收錄可辨的細字和旁訓。查食物日語讀法請同看逐欄本與原圖。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，原有疑讀照留。○ 代表書中圈點，、代表短頓點。均照原書，不另加現代句讀。 共 758 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The preface begins at 003 L. In the contents (007–010), read the three tiers from top to bottom and each tier from right to left. The main text opens at 011 L, the reprint postscript at 053 L. The imprint appears at 055. Frame 056 shows a second view of that opening. The reading text omits pronunciation glosses. Consult the column text for Japanese readings.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 5081 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 133 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 131 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分別留存，逐幅核圖檢查異讀、小字、圈點、行草及透印，附訂正、保留與待核紀錄。逐欄本依右至左欄序，保留可辨訓讀符號。連讀本略訓，未新增現代標點。品名、行草與密集訓點請並看原圖。</p><p>Two separate AI readings were checked against each frame, including small print, reading marks, cursive script and show-through. The continuous text omits reading glosses. Check food names and small or cursive characters against the scans.</p>

## Notes

<p>「食医要論」（題簽「食醫要編」、千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 77937。第 2 幅題籤作《食醫要編》，館目作《食医要論》。第 55、56 幅為同葉兩次拍攝，重複文字只計一次。此為歷史文獻。</p><p>Source DOI 10.20730/300055148, shelfmark 77937. The cover reads Shokui yōhen. The catalogue uses Shokui yōron. Frames 055 and 056 show the same opening with a corner lifted in the second view. No scans are distributed. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《食醫要編》（館目《食醫要論》，元政，文政七年刊，千葉大學附屬圖書館亥鼻分館，國書 300055148） / Shokui yōhen (Shokui yōron) — Food and Medicine in Edo Japan, 1824*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25424760

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055148-shokui-yohen/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
