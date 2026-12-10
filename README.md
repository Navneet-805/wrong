# js-quiz-assignment
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Basic JavaScript Quiz</title>

  <!-- ================= CSS: how the quiz looks ================= -->
  <style>
    * { box-sizing: border-box; }

    body {
      font-family: Arial, sans-serif;
      background: #eef2f7;
      display: flex;
      justify-content: center;
      padding: 30px 15px;
      margin: 0;
    }

    .quiz-box {
      background: #ffffff;
      width: 100%;
      max-width: 560px;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.12);
    }

    h1 { margin-top: 0; font-size: 24px; text-align: center; }

    .progress { color: #666; font-size: 14px; margin-bottom: 10px; }

    .question { font-size: 18px; font-weight: bold; margin-bottom: 15px; }

    code {
      background: #f1f1f1;
      padding: 2px 6px;
      border-radius: 4px;
      font-family: Consolas, monospace;
    }

    .option {
      display: block;
      width: 100%;
      text-align: left;
      padding: 12px;
      margin-bottom: 10px;
      font-size: 16px;
      border: 2px solid #d0d7e2;
      border-radius: 8px;
      background: #fff;
      cursor: pointer;
    }
    .option:hover { background: #f0f5ff; }

    /* Classes added by JavaScript after the user answers */
    .option.correct { background: #d4f5dc; border-color: #2e9e4f; }
    .option.wrong   { background: #fbd9d9; border-color: #d93a3a; }

    .feedback { min-height: 24px; margin: 10px 0; font-weight: bold; }

    .next-btn, .restart-btn {
      background: #3b6fe0;
      color: #fff;
      border: none;
      padding: 12px 22px;
      font-size: 16px;
      border-radius: 8px;
      cursor: pointer;
    }
    .next-btn:disabled { background: #aab6d3; cursor: not-allowed; }

    .result { text-align: center; }
    .score  { font-size: 40px; font-weight: bold; margin: 10px 0; }

    .hidden { display: none; }  /* used to show/hide sections */
  </style>
</head>

<body>
  <!-- ================= HTML: the structure ================= -->
  <div class="quiz-box">
    <h1>Basic JavaScript Quiz</h1>

    <!-- Quiz section -->
    <div id="quiz">
      <div class="progress" id="progress"></div>
      <div class="question" id="question"></div>
      <div id="options"></div>
      <div class="feedback" id="feedback"></div>
      <button class="next-btn" id="nextBtn" disabled>Next</button>
    </div>

    <!-- Result section (hidden until the quiz ends) -->
    <div id="result" class="result hidden">
      <h2>Quiz finished!</h2>
      <div class="score" id="score"></div>
      <p id="message"></p>
      <button class="restart-btn" id="restartBtn">Try again</button>
    </div>
  </div>

  <!-- ================= JavaScript: how the quiz works ================= -->
  <script>
    // 1. The questions: an array of objects.
    //    "answer" is the INDEX (position) of the correct option, starting from 0.
    const questions = [
      {
        question: "Which keyword declares a variable whose value can change?",
        options: ["const", "let", "static", "fixed"],
        answer: 1
      },
      {
        question: "What does <code>typeof 42</code> return?",
        options: ['"number"', '"string"', '"integer"', '"digit"'],
        answer: 0
      },
      {
        question: "What is the result of <code>5 + \"5\"</code> in JavaScript?",
        options: ["10", "\"55\"", "NaN", "Error"],
        answer: 1
      },
      {
        question: "Which symbol is used for a single-line comment?",
        options: ["<!-- -->", "#", "//", "**"],
        answer: 2
      },
      {
        question: "Which operator checks equality of value AND type?",
        options: ["=", "==", "===", "!="],
        answer: 2
      },
      {
        question: "How do you print something in the browser console?",
        options: ["print('Hi')", "console.log('Hi')", "echo('Hi')", "log.console('Hi')"],
        answer: 1
      },
      {
        question: "Which loop runs a block of code a fixed number of times?",
        options: ["for loop", "if statement", "switch", "function"],
        answer: 0
      },
      {
        question: "What is the index of the first element in an array?",
        options: ["1", "-1", "0", "first"],
        answer: 2
      }
    ];

    // 2. Variables that keep track of the quiz state
    let currentIndex = 0;   // which question we are on
    let score = 0;          // how many answers were correct
    let answered = false;   // has the user already answered this question?

    // 3. Grab the HTML elements we need to change
    const progressEl = document.getElementById("progress");
    const questionEl = document.getElementById("question");
    const optionsEl  = document.getElementById("options");
    const feedbackEl = document.getElementById("feedback");
    const nextBtn    = document.getElementById("nextBtn");
    const quizEl     = document.getElementById("quiz");
    const resultEl   = document.getElementById("result");
    const scoreEl    = document.getElementById("score");
    const messageEl  = document.getElementById("message");
    const restartBtn = document.getElementById("restartBtn");

    // 4. Show the current question on the page
    function showQuestion() {
      answered = false;
      feedbackEl.textContent = "";
      nextBtn.disabled = true;

      const q = questions[currentIndex];
      progressEl.textContent = "Question " + (currentIndex + 1) + " of " + questions.length;
      questionEl.innerHTML = q.question;
      optionsEl.innerHTML = "";   // remove old options

      // Create one button for each option
      q.options.forEach(function (text, index) {
        const btn = document.createElement("button");
        btn.className = "option";
        btn.textContent = text;
        btn.addEventListener("click", function () {
          checkAnswer(index);
        });
        optionsEl.appendChild(btn);
      });

      // Change the button text on the last question
      nextBtn.textContent =
        currentIndex === questions.length - 1 ? "Finish" : "Next";
    }

    // 5. Check the answer the user clicked
    function checkAnswer(selectedIndex) {
      if (answered) return;   // ignore extra clicks
      answered = true;

      const correctIndex = questions[currentIndex].answer;
      const buttons = document.querySelectorAll(".option");

      if (selectedIndex === correctIndex) {
        score++;
        buttons[selectedIndex].classList.add("correct");
        feedbackEl.textContent = "✅ Correct!";
      } else {
        buttons[selectedIndex].classList.add("wrong");
        buttons[correctIndex].classList.add("correct");
        feedbackEl.textContent = "❌ Wrong. The correct answer is highlighted.";
      }

      nextBtn.disabled = false;
    }

    // 6. Go to the next question or finish
    nextBtn.addEventListener("click", function () {
      currentIndex++;
      if (currentIndex < questions.length) {
        showQuestion();
      } else {
        showResult();
      }
    });

    // 7. Show the final score
    function showResult() {
      quizEl.classList.add("hidden");
      resultEl.classList.remove("hidden");
      scoreEl.textContent = score + " / " + questions.length;

      if (score === questions.length) {
        messageEl.textContent = "Perfect score! 🎉";
      } else if (score >= questions.length / 2) {
        messageEl.textContent = "Good job! Keep practising.";
      } else {
        messageEl.textContent = "Review the basics and try again.";
      }
    }

    // 8. Restart the quiz
    restartBtn.addEventListener("click", function () {
      currentIndex = 0;
      score = 0;
      resultEl.classList.add("hidden");
      quizEl.classList.remove("hidden");
      showQuestion();
    });

    // 9. Start the quiz when the page loads
    showQuestion();
  </script>
</body>
</html>
