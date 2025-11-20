<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="styles.css">
  <title>تطبيق الأذكار والصوت</title>
</head>
<body>
  <div class="container">
    <h1>تطبيق الأذكار</h1>
    <div class="categories">
      <button onclick="showAzkar('morning')">أذكار الصباح</button>
      <button onclick="showAzkar('evening')">أذكار المساء</button>
      <button onclick="showAzkar('afterPrayer')">أذكار بعد الصلاة</button>
      <button onclick="showQuran()">القرآن الكريم</button>
    </div>
    <ul id="azkarList"></ul>
    <div id="audioPlayer"></div>
  </div>
  <script src="script.js"></script>
</body>
</html>body {
  font-family: Arial, sans-serif;
  text-align: center;
  background-color: #f0f0f0;
}

.container {
  background-color: #fff;
  width: 90%;
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

button {
  padding: 10px;
  margin: 5px;
  cursor: pointer;
}

li {
  list-style: none;
  padding: 10px;
  margin: 5px 0;
  background-color: #eee;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
}const azkar = {
  morning: [
    { text: "أصبحنا وأصبح الملك لله", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" },
    { text: "اللهم ما أصبح بي من نعمة أو بأحد من خلقك…", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" }
  ],
  evening: [
    { text: "أمسينا وأمسى الملك لله", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3" },
    { text: "اللهم ما أمسينا من نعمة أو بأحد من خلقك…", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3" }
  ],
  afterPrayer: [
    { text: "سبحان الله", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3" },
    { text: "الحمد لله", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3" },
    { text: "الله أكبر", audio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-7.mp3" }
  ]
};

function showAzkar(category) {
  const list = document.getElementById('azkarList');
  list.innerHTML = '';
  azkar[category].forEach(item => {
    const li = document.createElement('li');
    li.textContent = item.text;
    const playBtn = document.createElement('button');
    playBtn.textContent = 'تشغيل الصوت';
    playBtn.onclick = () => playAudio(item.audio);
    li.appendChild(playBtn);
    list.appendChild(li);
  });
}

function playAudio(url){
  const playerDiv = document.getElementById('audioPlayer');
  playerDiv.innerHTML = `<audio controls autoplay src="${url}"></audio>`;
}

function showQuran(){
  const playerDiv = document.getElementById('audioPlayer');
  playerDiv.innerHTML = `<audio controls autoplay src="https://verses.quran.com/Al-Fatiha.mp3"></audio>`;
}
