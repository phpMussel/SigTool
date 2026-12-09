### 如何安裝：

安裝前請檢查要求。 如果這些不符合，SigTool將無法正常運行。

#### 要求：
- __是給 SigTool &lt;=1.0.2:__ PHP &gt;=7.0.3 用phar支援（PHP &gt;=7.2.0 建議）。
- __是給 SigTool 1.0.3:__ PHP &gt;=7.0.3 （PHP &gt;=7.2.0 建議）。
- __是給 SigTool v2:__ PHP &gt;=7.2.0.
- __所有版本:__ *至少* &gt;=681 MB 的可用RAM（但是，強烈建議至少 &gt;=1 GB）。
- __所有版本:__ 大約 300 MB 的可用磁盤空間（此數字可能因特徵碼資料庫的迭代而異）。
- __所有版本:__ 能夠在 CLI 模式下操作 PHP （例如，命令提示符、終端、shell、bash等）。

安裝SigTool 的推薦方法是透過 Composer。

`composer require phpmussel/sigtool`

或者，您可以直接從GitHub克隆儲存庫或下載ZIP。

---


### 如何使用：

請注意，SigTool 不是基於PHP 的網路應用程序（或「web-app」）！ SigTool 是基於PHP 的 CLI 應用程序（或「CLI-app」）旨在與終端，shell等一起使用。 可以透過使用`SigTool.php`檔案作為第一個參數調用PHP二進制來調用它：

`$ php SigTool.php`

當調用SigTool時，將顯示幫助資訊，列出了在運行SigTool時可以使用的參數。

可以使用的參數：
- 沒有參數：顯示此幫助資訊。
- `x`：從 `daily.cvd` 和 `main.cvd` 中提取特徵碼檔案。
- `p`：處理用於phpMussel 的特徵碼檔案。

產生的產出是各種phpMussel特徵碼檔案直接從ClamAV特徵碼資料庫生成，有兩種形式：
- 可以直接插入在`/vault/signatures/`目錄的特徵碼檔案。
- GZ壓縮的特徵碼檔案副本，可用於更新`phpMussel/Signatures`儲存庫。

輸出直接生成到與`SigTool.php`相同的目錄中。 源檔案和所有臨時工作檔案將在操作過程中被刪除（所以，如果您想保留「daily.cvd」和「main.cvd」的副本，您應該在處理特徵碼檔案之前進行複制）。

當使用SigTool 生成新特徵碼檔案時，您的電腦的防病毒掃描程序可能會嘗試刪除或隔離新生成的特徵碼檔案。 這有時會發生因為，當您的防病毒執行掃描時，特徵碼檔案可能包含看起來很惡毒的資料。 但是，SigTool 生成的特徵碼檔案不包含任何可執行代碼，並且完全是良性的。 如果遇到此問題，可以嘗試暫時停用防病毒掃描程序，或設定您的防病毒掃描程序將在白名單中包括您的生成新特徵碼檔案的目錄。

如果`signatures.dat` YAML檔案在處理時包含在同一目錄中，版本資訊和校驗和將相應更新（所以，當使用SigTool於更新`phpMussel/Signatures`儲存庫，這應該包括在內）。

*注意：如果您是 phpMussel用戶，請記住，特徵碼檔案必須是「活性」以便正常工作！ 如果您使用SigTool於生成新的特徵碼檔案，您可以透過在phpMussel設定「Active」指令中列出它們來「啟用」它們。 如果您正在使用前端更新頁面來安裝和更新特徵碼檔案，您可以從前端更新頁面直接「啟用」他們。 但是，使用這兩種方法是不必要的。 此外，為了最佳的 phpMussel性能，建議您僅使用安裝所需的特徵碼檔案（例如，如果某些特定類型的檔案被列入黑名單，您可能不需要與該類型的檔案相對應的特徵碼檔案；分析將被阻止的檔案是多餘的工作，可以顯著減慢掃描過程）。*

使用SigTool 的視頻演示在YouTube上可用： __[youtu.be/f2LfjY1HzRI](https://youtu.be/f2LfjY1HzRI)__

---


### 由SigTool 生成的特徵碼檔案列表：
特徵碼檔案 | 說明
---|---
clamav.hdb | 用於所有檔案類型；它使用檔案哈希。
clamav.htdb | 用於HTML檔案；它使用HTML規範化資料。
clamav_regex.htdb | 用於HTML檔案；它使用HTML規範化資料；特徵碼可以包含正則表達式。
clamav.mdb | 用於PE檔案；它使用PE部分元資料。
clamav.ndb | 用於所有檔案類型；它使用ANSI規範化資料。
clamav_regex.ndb | 用於所有檔案類型；它使用ANSI規範化資料；特徵碼可以包含正則表達式。
clamav.db | 用於所有檔案類型；它使用原始資料。
clamav_regex.db | 用於所有檔案類型；它使用原始資料；特徵碼可以包含正則表達式。
clamav_elf.db | 用於ELF檔案；它使用原始資料。
clamav_elf_regex.db | 用於ELF檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_email.db | 用於EML檔案；它使用原始資料。
clamav_email_regex.db | 用於EML檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_exe.db | 用於PE檔案；它使用原始資料。
clamav_exe_regex.db | 用於PE檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_graphics.db | 用於圖像檔案；它使用原始資料。
clamav_graphics_regex.db | 用於圖像檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_java.db | 用於Java檔案；它使用原始資料。
clamav_java_regex.db | 用於Java檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_macho.db | 用於Mach-O檔案；它使用原始資料。
clamav_macho_regex.db | 用於Mach-O檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_ole.db | 用於OLE對象；它使用原始資料。
clamav_ole_regex.db | 用於OLE對象；它使用原始資料；特徵碼可以包含正則表達式。
clamav_pdf.db | 用於PDF檔案；它使用原始資料。
clamav_pdf_regex.db | 用於PDF檔案；它使用原始資料；特徵碼可以包含正則表達式。
clamav_swf.db | 用於SWF檔案；它使用原始資料。
clamav_swf_regex.db | 用於SWF檔案；它使用原始資料；特徵碼可以包含正則表達式。

---


### 關於特徵碼檔案擴展名：
*這些資訊將在未來擴大。*

- __cedb__: 複雜擴展特徵碼檔案（這是為 phpMussel 建立的格式，並且與 ClamAV 特徵碼資料庫無關；SigTool 不使用此擴展名生成任何特徵碼檔案；這些是為 `phpMussel/Signatures` 儲存庫手動編寫的；`clamav.cedb` 包含了以前版本的 ClamAV 特征码数据库中某些已弃用/过时修改的特征码，被认为对 phpMussel 具有持续的用处）。 基于由phpMussel 生成的扩展元数据的各种规则的特征码檔案使用此扩展。
- __db__: 預設特徵碼檔案（這些是從 `daily.cvd` 和 `main.cvd` 包含的 `.ndb` 特徵碼檔案中提取的）。 這些特徵碼檔案直接與檔案內容一起工作。
- __fdb__: 檔案名特徵碼檔案（ClamAV 特征码数据库以前支援的檔案名特征码，但不再是；SigTool 不會使用此擴展名生成任何特徵碼檔案；因為它被認為對 phpMussel 是有用）。 這些特徵碼檔案使用檔案名。
- __hdb__: 哈希特徵碼檔案（這些是從 `daily.cvd` 和 `main.cvd` 包含的 `.hdb` 特徵碼檔案中提取的）。 這些特徵碼檔案使用哈希。
- __htdb__: HTML 特徵碼檔案（這些是從 `daily.cvd` 和 `main.cvd` 包含的 `.ndb` 特徵碼檔案中提取的）。 這些特徵碼檔案使用 HTML 預設化內容。
- __mdb__: PE 部分特徵碼檔案（這些是從 `daily.cvd` 和 `main.cvd` 包含的 `.mdb` 特徵碼檔案中提取的）。 這些特徵碼檔案使用 PE 部分元資料。
- __medb__: PE 擴展特徵碼檔案（這是為 phpMussel 建立的格式，並且與ClamAV特徵碼資料庫無關；SigTool 不會使用此擴展名生成任何特徵碼檔案；這些是為 `phpMussel/Signatures` 儲存庫手動編寫的）。 這些特徵碼檔案使用PE元資料（除了PE部分元資料）。
- __ndb__: 預設化特徵碼檔案（這些是從 `daily.cvd` 和 `main.cvd` 包含的 `.ndb` 特徵碼檔案中提取的）。 這些特徵碼檔案使用 ANSI 預設化內容。
- __udb__: URL 特徵碼檔案（這是為 phpMussel 建立的格式，並且與ClamAV特徵碼資料庫無關；SigTool 目前不使用此擴展名生成任何特徵碼檔案，但這可能會在將來發生變化；目前，這些是為 `phpMussel/Signatures` 儲存庫手動編寫的）。 這些特徵碼檔案使用URL。
- __ldb__: 邏輯特徵碼檔案（最終，為未來的 SigTool 版本，這些將從 `.ldb` 特徵碼檔案中提取的，但 SigTool 或 phpMussel 尚不支援）。 這些特徵碼檔案使用各種邏輯規則。


---


最後更新：2026 年 12 月 9 日。
