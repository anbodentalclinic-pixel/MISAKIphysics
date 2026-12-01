# 中学物理 集中復習

ワーク「中学の物理」に沿って復習するアプリです。最初の画面で章を選びます。

- **第1章 身のまわりの現象**(ワーク p4〜47):光の反射/光の屈折・全反射/凸レンズ/音の性質と波/力のはたらき
- **第2章 電流とその利用**(ワーク p48〜111):回路と電流・電圧/オームの法則/電気とそのエネルギー/電流の正体/電流と磁界/電磁誘導
- **第3章 運動とエネルギー**(ワーク p122〜177):力の合成と分解・水圧と浮力/力がはたらく運動/力がはたらかない運動/仕事と仕事率/力学的エネルギー/いろいろなエネルギーとその移り変わり
- **第4章 自然・科学技術と人間**(ワーク p178〜185):エネルギー資源と物質/科学技術の発展と人間の生活。補講(レンズの式 p190〜191)は第1章の凸レンズに「高校へ」として配置
- **1周目(7日間)**:①要点の穴うめチェック → ②ワークの問題 で1冊を通す。確認問題(オリジナルの類題)で使う考え方は、各単元の要点の後半「問題で使う考え方」にまとめてあり、1周目では確認問題は解きません。ラボ(ギミック)は飛ばし、要点・確認問題・ワークの各画面の「💡ヒント」から必要なときだけ開く(問題の画面に重ねて開くので、解いている途中でも戻れます)
- **要点の図解とミニクイズ**:①要点の各項目の下に、最初から開いた状態で図とミニクイズがあり、その要点の意味を図・「つまり」の一文・2択のミニクイズで確かめられます(全240項目)。動きで見たほうがわかりやすい80項目(光や電流の流れ、波、斜面を下る球、ふりこ、磁石の出し入れなど)は図が自動でアニメーションします。ギミックのラボとは別で、操作は不要、音も出ないので電車の中でも使えます。ミニクイズの結果はレベル「M」として記録されます。
- **2周目**:まちがえたところ(言えなかった要点、×・△のワーク)を、ギミックを見ながら理解する。単元を開くとギミックの下に×△の一覧と解説が出て、確認問題は「④類題」として2周目に使えます。解き直して○になると「解決ずみ」に移ります
- **プラン**:1周目は 1日目 光(3単元)/2日目 音・力/3日目 回路・オーム・電力/4日目 電流の正体・磁界・電磁誘導/5日目 力の合成・運動(3単元)/6日目 仕事・エネルギー(3単元)/7日目 第4章。日付は固定していません
- **ラボ**:第1章12種類、第2章16種類、第3章19種類、第4章8種類。第2章・第3章には指で回せる立体(3D)のラボ(磁界・モーター・斜面上の力・放物運動・ジェットコースターなど)と、効果音があります。効果音は最初の画面でON/OFFできます
- **高校へのアクセス**は別の単元にせず、対応する中学内容のすぐ後に配置(第1章:波・定常波・ドップラー効果/第2章:キルヒホッフの法則・ホイートストンブリッジ・ジュールの法則・比熱・絶対温度・原子核の崩壊と半減期・直線電流の磁界・レンツの法則・変圧器と送電/第3章:加速度と等加速度直線運動・自由落下・運動方程式・放物運動・mgh と ½mv²)
- **ワーク連動**:ワークの問題を第1章67項目・第2章51項目・第3章47項目(第4章は問題ページの写真がないため0項目)に分け、段階的なヒント・解き方・関連ラボを表示。解いたら○△×を記録
- 確認問題は第1章68問、第2章78問、第3章78問、第4章23問

## 保護者モード

ホームの一番下の「保護者モード」から、単元ごとにラボ・要点・ワーク連動(全ヒントと答えの目安)・確認問題(正解と解説)を一覧できます。各項目に本人の実施状況も表示します。ここで見ても学習記録には残りません。ロックはかけていないので、本人も開けます。

## 公開方法(GitHub Pages)

1. このフォルダの中身(index.html・icon.png・.nojekyll・README.md)をリポジトリに置く
2. Settings → Pages → Branch を main / (root) にして保存

## 成績をスプレッドシートに残す

記録は端末のブラウザに保存されます。ホームの「成績と復習リスト」から出力します。

- **CSVをダウンロード**:Excel・Googleスプレッドシートでそのまま開けます
- **コピー**:シートのA1に貼り付けると列に分かれます
- 列:日付/時刻/日程(章と日)/単元/問題ID/レベル/問題/自分の答え/正解/結果/秒/回数

### 自動記録と、端末をまたいだ同期(地理スタディエイドと同じ方式)

記録用シート「美咲 物理 学習記録」に、1問ごとに1行ずつ追記します。あわせて進み具合を「同期」シートに保存し、iPhoneとiPadなど別の端末でも同じ進み具合になります。

1. スプレッドシートを開く → 拡張機能 → Apps Script
2. 下のコードを貼り付けて保存(以前のコードがあれば全部入れかえる)
3. デプロイ → 新しいデプロイ → 種類「ウェブアプリ」、実行ユーザー「自分」、アクセス「全員」
   以前のコードから入れかえたときは、デプロイを管理 → 編集(鉛筆)→ バージョン「新バージョン」→ デプロイ(URLは変わりません)
4. 記録先のURLは index.html の `GAS_DEFAULT` に書きこんであるので、どの端末も開くだけでつながります(端末ごとの設定は不要)。URLを替えたときは `GAS_DEFAULT` を書きかえます

```js
// 「美咲 物理 学習記録」用 Apps Script(記録の追記 + 端末間の同期)
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  if (d.rows && d.rows.length) {
    const sh = ss.getSheetByName('記録') || ss.insertSheet('記録');
    if (sh.getLastRow() === 0) sh.appendRow(d.head);
    sh.getRange(sh.getLastRow() + 1, 1, d.rows.length, d.rows[0].length).setValues(d.rows);
  }
  if (d.reset || d.state) {
    const lock = LockService.getScriptLock();
    lock.waitLock(20000);
    try {
      const cur = readState_(ss);
      if (d.reset) { if ((d.ep || 0) > (cur.ep || 0)) writeState_(ss, { ep: d.ep, log: [] }); }
      else if ((d.state.ep || 0) > (cur.ep || 0)) writeState_(ss, merge_({ ep: d.state.ep, log: [] }, d.state));
      else if ((d.state.ep || 0) === (cur.ep || 0)) writeState_(ss, merge_(cur, d.state));
    } finally { lock.releaseLock(); }
  }
  return ContentService.createTextOutput('ok');
}
function doGet(e) {
  const out = JSON.stringify(readState_(SpreadsheetApp.getActiveSpreadsheet()));
  const cb = e && e.parameter && e.parameter.callback;
  if (cb && /^[A-Za-z0-9_]+$/.test(cb)) return ContentService.createTextOutput(cb + '(' + out + ')').setMimeType(ContentService.MimeType.JAVASCRIPT);
  return ContentService.createTextOutput(out).setMimeType(ContentService.MimeType.JSON);
}
function syncSheet_(ss) { return ss.getSheetByName('同期') || ss.insertSheet('同期'); }
function readState_(ss) {
  const sh = syncSheet_(ss), n = sh.getLastRow();
  if (!n) return {};
  try { return JSON.parse(sh.getRange(1, 1, n, 1).getValues().map(function (r) { return r[0]; }).join('')); } catch (err) { return {}; }
}
function writeState_(ss, o) {
  const sh = syncSheet_(ss), s = JSON.stringify(o), rows = [];
  for (let i = 0; i < s.length; i += 40000) rows.push([s.slice(i, i + 40000)]);
  sh.clearContents();
  sh.getRange(1, 1, rows.length, 1).setNumberFormat('@').setValues(rows);
}
function merge_(a, b) {
  const seen = {}; a.log = a.log || [];
  a.log.forEach(function (x) { seen[x[0] + '|' + x[1]] = 1; });
  (b.log || []).forEach(function (x) { const k = x[0] + '|' + x[1]; if (!seen[k]) { seen[k] = 1; a.log.push(x); } });
  a.log.sort(function (x, y) { return x[0] - y[0]; });
  if (a.log.length > 8000) a.log = a.log.slice(-8000);
  return a;
}
```

- アプリを開いたとき(と、1分以上はなれてもどったとき)に、ほかの端末の記録を取りこみます
- 答えると、数秒後にその端末の分を送ります。通信できないときは端末にためて、次につながったときに送ります
- 成績画面の「記録をすべて消す」は、ほかの端末にも次に開いたときに伝わります(「記録」シートの行は残ります)
- 「同期」シートの中身は機械用の文字列なので、さわらないでください
- 「復習リスト」「単元別まとめ」「日ごと」のシートは、「記録」から自動で集計されます

URLを知っている人は誰でもシートに書き込めるので、URLは公開しないでください。
