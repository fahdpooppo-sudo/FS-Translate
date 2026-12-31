<p align="left">
  <img src="docs/icon.png" width="48" height="48" align="absmiddle" alt="FS Translate" />
  &nbsp;<b><font size="6">FS Translate</font></b>
</p>

<p align="left">
  <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases/latest">
    <img src="https://img.shields.io/github/v/release/fahdpooppo-sudo/FS-Translate?label=RELEASE&color=4c1&style=for-the-badge" alt="Release" />
  </a>
  <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases">
    <img src="https://img.shields.io/github/downloads/fahdpooppo-sudo/FS-Translate/total?label=DOWNLOADS&color=007ec6&style=for-the-badge" alt="Downloads" />
  </a>
  <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases/latest">
    <img src="https://img.shields.io/badge/ANDROID-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
  </a>
  <a href="./license">
    <img src="https://img.shields.io/badge/LICENSE-PROPRIETARY-D4AF37?style=for-the-badge" alt="Proprietary License" />
  </a>
</p>

<p>
  <b>FS Translate</b> is a fast, ad-free, privacy-first instant screen, image, and text translator for Android — combining on-device OCR, <b>59 offline languages</b> (Google ML Kit), smart visual blending without ugly black boxes, a 4-side custom translation zone, batch image translation, and floating quick controls in one lightweight app.
</p>

<hr />

<h2>Screenshots</h2>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home.png" width="180" alt="Home" /></td>
    <td align="center"><img src="docs/screenshots/image.png" width="180" alt="Image Translate" /></td>
    <td align="center"><img src="docs/screenshots/languages.png" width="180" alt="Languages" /></td>
    <td align="center"><img src="docs/screenshots/settings.png" width="180" alt="Settings" /></td>
  </tr>
</table>

<hr />

<h2>What's New in v0.5</h2>

<ul>
  <li>Fixed live screen translation accuracy (<code>1080px</code> capture clarity, better OCR filtering, and fixed crop coordinate offset)</li>
  <li>Prevented blinking/disappearing translations during screen updates</li>
  <li>Added 4-side move &amp; resize controls (top, bottom, left, right) with live preview and quick presets</li>
  <li>Replaced duplicate floating button toggles with a single clean selector (<code>None</code> / <code>Translate Bubble</code> / <code>Quick Lens</code>)</li>
  <li>Fixed batch image translation to display all translated images with carousel controls and thumbnail strip</li>
  <li>Added GitHub Releases (<code>models-v1</code>) on-demand language pack downloader with SHA-256 verification</li>
  <li>Updated proprietary software license for <b>FS Translate</b> (<b>F-Studio</b>)</li>
</ul>

<hr />

<h2>Features</h2>

<ul>
  <li><b>100% On-Device Translation:</b> Screen capture, OCR, and translation run locally on your phone with zero cloud uploads.</li>
  <li><b>Smart Visual Blending:</b> Matches original text color and applies soft local blur instead of solid black rectangles.</li>
  <li><b>59 Offline Languages + Extended Packs:</b> Download ML Kit packs directly, plus optional quantized <code>OPUS-MT</code> (<code>int8</code>) packs from <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases/tag/models-v1"><code>models-v1</code></a>.</li>
  <li><b>Text &amp; Batch Image Translator:</b> Translate single text (with local history &amp; custom glossary) or multiple images at once with Before/After compare, Save, and Share.</li>
  <li><b>Floating Control &amp; Quick Settings Tile:</b> Toggle translation from anywhere or use the draggable <b>Translate Bubble</b> or <b>Magnifier Lens</b> (with offline speech &amp; copy).</li>
</ul>

<hr />

<h2>Requirements</h2>

<ul>
  <li><b>Android 8.0 (Oreo) or above (API 26+)</b></li>
  <li><code>arm64-v8a</code> device architecture</li>
</ul>

<hr />

<h2>Download</h2>

<p>
  <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases/latest">
    <img src="https://img.shields.io/badge/GET%20IT%20ON-GITHUB%20RELEASES-181717?style=for-the-badge&logo=github&logoColor=white" alt="Get it on GitHub Releases" />
  </a>
  <br />
  <a href="https://f-studio-apps.foo.ng/FS-Translate">
    <img src="https://img.shields.io/badge/GET%20IT%20ON-F--STUDIO%20APPS-D4AF37?style=for-the-badge&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8%2F9hAAACwElEQVR42k2Ty0%2BUZxTGf%2Bd9v8tcQGFEGDFhkEEKljQ1jQ0SUWO9YCJR01i3%2FQO6bNJdE9y6sGm6bpqauGg0jcQAoahRE7BC0RY1ymVwFGlaFoodZr65MG8X3zcj7%2FK85%2FKc8zyP1G1vNoggohAREEEQlNaABDEFGESU%2F1%2FNU1iVYkSCAoXWGs%2FzAEAEpTThcARjjJ8XFIsI1uauWluUSiXWMxmSHV2cHDiHMYaRG9dILy0QranFsmyMMQhBo%2Fp4i5EAdjaXJRbbzolTnxPfsZPx4WuEwhGOnzrHUmqB8dEh1t6%2BIRKtqQ6V2I6EkQD%2Bp72H6e37jL9m7vP365d4uSyPpicxpsyZ81%2Byd98B7k%2FcZWZ6MriZwlJKk%2Fc8dnd203f4OD9c%2FJaV9AKDl36i%2FYNuUnNPuXdrhNGhX5i8%2BxtffX2B1dV%2FSS0%2BJxSKYIkIBnBcl%2FTSPCvpRWrrG%2FByOdb%2Fe0drsoP4zhaU1oz%2BepmX6UVc1wWDf8QqLQYcx0U7LqVSCcuyyK5nGLr6MxN3xshk3qHdCLZtYwyI8llQlV18Gv1njMF2XOaezTL78HfCkSi2bQefVHWAKFSFDqUUhUKejUIey7bJe1k6uz%2Fmm8Hv2H%2FwGIV8gY1ikUKh4E8PRGZVi4tFErvaaU4kWUnPs7VuG4%2BmJrjy4%2Fc4bpiil6M50UZLa5LZJ48RpX0qmxKdpgJ%2FX08fPb2H%2BHN6gqXUHK9eLPLPcootsUb6B77go096mZqa5OEfD1AqEGBTa5ep7JTLZqmPNXC0%2FzRNjY3cHruO47gc6T%2FL8vIrbo2PsLb2lki0hop2JL5rT9VMWmtKpQ1yuSxtyQ6O9g9gjOHm2DDpdIpotAbLdnxPBDeQeNuHRnhvKFEKrTT5vIcBRBRKKUIVM7HJjaKwKq6qahsomzJuKPw%2BJopy2SDKh73Zwf8DJaf0ZaUg7j8AAAAASUVORK5CYII%3D" alt="Get it on F-Studio Apps" />
  </a>
</p>

<blockquote>
  Direct file: <code>FS-Translate-v0.5.apk</code> — <a href="https://github.com/fahdpooppo-sudo/FS-Translate/releases">View all releases</a>
</blockquote>

<hr />

<h2>License</h2>

<p>
  Copyright &copy; 2026 <b>F-Studio</b>. All Rights Reserved.<br />
  See <a href="./license"><code>license</code></a> for full terms. Official source: <a href="https://f-studio-apps.foo.ng">https://f-studio-apps.foo.ng</a>
</p>
