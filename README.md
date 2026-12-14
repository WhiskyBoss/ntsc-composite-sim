# NTSC 複合訊號模擬 · NTSC Composite Sim

訊號層級模擬：RGB ↔ YIQ（FCC 矩陣），色度 I/Q 以 3.579545 MHz 副載波正交調變（4fsc 取樣、相鄰行相位反轉）疊加亮度形成複合訊號；解碼以 1H 梳狀濾波器／陷波／無分離三種 Y/C 分離方式對照，演示色彩滲漏（色度頻寬）、偽色（artifact color，黑白細條紋）、點爬行與相位誤差造成的色相偏移。

單一 `index.html`、零外部相依、繁體中文 UI。核心邏輯掛在 `window.__app`（`rgbToYiq`/`yiqToRgb`/`encodeComposite`/`decodeComposite`/`measureBleed` 等）。

非營利教育用途。省略同步脈衝、burst 鎖相、伽瑪與 RF 調變，為教學近似。
