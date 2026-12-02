---
title: "測試taiwan.md嵌入功能：台灣小卡"
date: 2026-12-02
---
# Little facts about Taiwan

<iframe src="https://taiwan.md/embed/stat/?id=rainfall&amp;lang=en&amp;theme=light" title="Taiwan.md 台灣數據小卡" loading="lazy" style="width:100%;border:0;" height="300"></iframe>
<script>
window.addEventListener('message', function (e) {
  if (e.origin !== 'https://taiwan.md' || !e.data || e.data.type !== 'twmd-embed-height') return;
  var frames = document.getElementsByTagName('iframe');
  for (var i = 0; i < frames.length; i++) {
    if (frames[i].contentWindow === e.source) frames[i].style.height = e.data.height + 'px';
  }
});
</script>

# Forest coverage

<iframe src="https://taiwan.md/embed/stat/?id=forest-cover&amp;lang=en&amp;theme=light" title="Taiwan.md 台灣數據小卡" loading="lazy" style="width:100%;border:0;" height="300"></iframe>
<script>
window.addEventListener('message', function (e) {
  if (e.origin !== 'https://taiwan.md' || !e.data || e.data.type !== 'twmd-embed-height') return;
  var frames = document.getElementsByTagName('iframe');
  for (var i = 0; i < frames.length; i++) {
    if (frames[i].contentWindow === e.source) frames[i].style.height = e.data.height + 'px';
  }
});
</script>