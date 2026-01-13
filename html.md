<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ICT Quiz</title>

<script src="https://cdn.tailwindcss.com"></script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>
</head>

<body class="bg-gray-100 flex justify-center items-center min-h-screen">

<div class="bg-white p-6 rounded shadow w-full max-w-xl">

<h1 class="text-2xl font-bold text-center mb-4 text-red-800">
ICT QUIZ
</h1>

<p id="question" class="mb-4 font-semibold"></p>

<div id="choices" class="space-y-2"></div>

<button
  id="nextBtn"
  onclick="nextQuestion()"
  class="hidden mt-4 w-full bg-red-700 text-white py-2 rounded">
Next
</button>

<p id="result" class="hidden text-center font-bold text-xl mt-4"></p>

</div>

<script>
/* ================= QUESTIONS ================= */
const quiz = [
  {
    question: "What does ICT stand for?",
    A: "Information and Communication Technology",
    B: "Internet and Computer Technique",
    C: "Information Computer Technology",
    D: "Integrated Communication Tool",
    answer: "A"
  },
  {
    question: "Which device is used to input data into a computer?",
    A: "Monitor",
    B: "Printer",
    C: "Keyboard",
    D: "Speaker",
    answer: "C"
  },
  {
    question: "What part of the computer is the brain?",
    A: "RAM",
    B: "Hard Drive",
    C: "Motherboard",
    D: "CPU",
    answer: "D"
  },
  {
    question: "Which is an example of system software?",
    A: "Microsoft Word",
    B: "Windows Operating System",
    C: "Google Chrome",
    D: "Adobe Photoshop",
    answer: "B"
  },
  {
    question: "What does RAM stand for?",
    A: "Read Access Memory",
    B: "Random Access Memory",
    C: "Run All Memory",
    D: "Readable Active Memory",
    answer: "B"
  },
  {
    question: "Which device produces a hard copy?",
    A: "Monitor",
    B: "Printer",
    C: "Speaker",
    D: "Keyboard",
    answer: "B"
  },
  {
    question: "Which device connects a computer to the internet?",
    A: "Modem",
    B: "Scanner",
    C: "Printer",
    D: "Flash Drive",
    answer: "A"
  },
  {
    question: "What does WWW stand for?",
    A: "World Wide Web",
    B: "Wide World Web",
    C: "Web World Wide",
    D: "World Web Window",
    answer: "A"
  },
  {
    question: "Which is a web browser?",
    A: "Microsoft Excel",
    B: "Google Chrome",
    C: "Windows",
    D: "Android",
    answer: "B"
  },
  {
    question: "What is the purpose of a firewall?",
    A: "To cool the computer",
    B: "To protect against unauthorized access",
    C: "To speed up the computer",
    D: "To store data",
    answer: "B"
  }
];

/* ================= LOGIC ================= */
let index = 0;
let score = 0;
let answered = false;

const questionEl = document.getElementById("question");
const choicesEl = document.getElementById("choices");
const nextBtn = document.getElementById("nextBtn");
const resultEl = document.getElementById("result");

function loadQuestion() {
  answered = false;
  nextBtn.classList.add("hidden");
  choicesEl.innerHTML = "";

  const q = quiz[index];
  questionEl.textContent = `${index + 1}. ${q.question}`;

  ["A","B","C","D"].forEach(letter => {
    const btn = document.createElement("button");
    btn.textContent = `${letter}. ${q[letter]}`;
    btn.className = "w-full border p-2 rounded hover:bg-gray-100";
    btn.onclick = () => checkAnswer(letter, btn);
    choicesEl.appendChild(btn);
  });
}

function checkAnswer(choice, button) {
  if (answered) return;
  answered = true;

  const correct = quiz[index].answer;
  const buttons = choicesEl.querySelectorAll("button");

  buttons.forEach(btn => {
    if (btn.textContent.startsWith(correct)) {
      btn.classList.add("bg-green-200");
    }
    btn.disabled = true;
  });

  if (choice === correct) {
    score++;
  } else {
    button.classList.add("bg-red-200");
  }

  nextBtn.classList.remove("hidden");
}

function nextQuestion() {
  index++;
  if (index < quiz.length) {
    loadQuestion();
  } else {
    showResult();
  }
}

function showResult() {
  questionEl.textContent = "";
  choicesEl.innerHTML = "";
  nextBtn.classList.add("hidden");
  resultEl.classList.remove("hidden");
  resultEl.textContent = `Your Score: ${score} / ${quiz.length}`;
}

loadQuestion();
</script>

</body>
</html>
