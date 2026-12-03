# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、42 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。按原書書面與直欄轉錄，正文大字片假名保留在原位置，較小的側訓附於各字位。序、跋的可辨原圈顯示於閱讀 TXT，界外印記、版心與不明墨點另記。

本機古籍 OCR 在 41 幅產出候選。第 42 幅封底無候選，直接依原圖確認。逐幅核讀原書正文、旁訓、原句圈與版心。逐幅評估正面印文、大片假名、欄側小假名及可辨圈點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 42 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates on 41 canvases. The back cover on frame 42 was checked directly. The original text, side readings, stops and foliation were reviewed against the images.The edition follows the original faces and vertical columns. Full-size katakana remains in the running text, with smaller readings anchored to the adjacent characters. Observed stops in the preface and afterword are included in the reading TXT. Seals, foliation and unclassified ink marks have separate entries. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003198) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003198/manifest.json)
