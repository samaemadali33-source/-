<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trivia Buzzer Board</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <div class="container">
        <h1>Trivia Buzzer Board</h1>
        
        <!-- Question Display -->
        <div class="section">
            <h2>Trivia Question</h2>
            <div id="questionDisplay" class="display-box"></div>
        </div>
        
        <!-- Timer Display -->
        <div class="section">
            <div id="timerDisplay" class="display-box">Timer: --</div>
        </div>
        
        <!-- Buzz Status -->
        <div class="section">
            <div id="buzzStatus" class="display-box">Press Space to Buzz!</div>
        </div>
        
        <!-- Answer Input Area -->
        <div class="section" id="answerArea">
            <input type="text" id="answerInput" placeholder="Your Answer">
            <button id="submitBtn" class="btn">Submit</button>
        </div>
        
        <!-- Feedback -->
        <div id="feedback" class="feedback"></div>
        
        <!-- Score Display -->
        <div class="section">
            <p id="scoreDisplay">Score: 0</p>
        </div>
        
        <!-- Next Question Button -->
        <div class="section">
            <button id="nextQuestionBtn" class="btn btn-secondary">Next Question</button>
        </div>
    </div>
    
    <script src="scripts/app.js"></script>
</body>
</html>








* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
    padding: 30px;
}

.container {
    max-width: 900px;
    margin: 0 auto;
    background-color: white;
    padding: 30px;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1 {
    text-align: center;
    color: #333;
    margin-bottom: 30px;
    font-size: 2rem;
}

h2 {
    font-size: 1.1rem;
    color: #555;
    margin-bottom: 10px;
}

.section {
    margin-bottom: 20px;
}

.display-box {
    width: 100%;
    padding: 15px;
    font-size: 16px;
    border: 1px solid #ccc;
    background-color: #fff;
    min-height: 50px;
    display: flex;
    align-items: center;
}

#answerInput {
    padding: 10px 15px;
    font-size: 14px;
    border: 1px solid #ccc;
    width: 250px;
    margin-right: 10px;
}

.btn {
    padding: 10px 20px;
    font-size: 14px;
    cursor: pointer;
    border: 1px solid #ccc;
    background-color: #e1e1e1;
    border-radius: 4px;
    transition: background-color 0.2s;
}

.btn:hover {
    background-color: #d0d0d0;
}

.btn-secondary {
    background-color: #f0f0f0;
}

.btn-secondary:hover {
    background-color: #e0e0e0;
}

.feedback {
    padding: 10px;
    margin: 10px 0;
    font-weight: bold;
    min-height: 40px;
}

.feedback.correct {
    color: green;
    background-color: #d4edda;
    border: 1px solid #c3e6cb;
}

.feedback.incorrect {
    color: red;
    background-color: #f8d7da;
    border: 1px solid #f5c6cb;
}

#scoreDisplay {
    font-size: 1.2rem;
    font-weight: bold;
    color: #333;
}

#buzzStatus.buzzed {
    background-color: #fff3cd;
    border: 2px solid #ffc107;
    font-weight: bold;
    color: #856404;
}










// ============================================
// Step 2: Store the trivia data
// ============================================
const triviaQuestions = [
    {
        question: "How many days are in a week?",
        answer: "7"
    },
    {
        question: "What is the capital of France?",
        answer: "Paris"
    },
    {
        question: "How many continents are there?",
        answer: "7"
    },
    {
        question: "What is 5 + 3?",
        answer: "8"
    },
    {
        question: "What color is the sky?",
        answer: "blue"
    }
];

// Track which question is active
let currentQuestion = 0;
let score = 0;
let countdownInterval = null;
let timeLeft = 10;
let hasBuzzed = false;

// Get DOM elements
const questionDisplay = document.getElementById('questionDisplay');
const timerDisplay = document.getElementById('timerDisplay');
const buzzStatus = document.getElementById('buzzStatus');
const answerInput = document.getElementById('answerInput');
const submitBtn = document.getElementById('submitBtn');
const answerArea = document.getElementById('answerArea');
const feedback = document.getElementById('feedback');
const scoreDisplay = document.getElementById('scoreDisplay');
const nextQuestionBtn = document.getElementById('nextQuestionBtn');

// ============================================
// Step 3: Display the first question on load
// ============================================
function displayQuestion() {
    // Clear any previous feedback
    feedback.textContent = '';
    feedback.className = 'feedback';
    
    // Clear answer input
    answerInput.value = '';
    
    // Reset buzz status
    buzzStatus.textContent = 'Press Space to Buzz!';
    buzzStatus.className = 'display-box';
    
    // Reset timer display
    timerDisplay.textContent = 'Timer: --';
    
    // Reset buzz flag
    hasBuzzed = false;
    
    // Display current question
    const currentQ = triviaQuestions[currentQuestion];
    questionDisplay.textContent = currentQ.question;
    
    console.log(`Displaying question ${currentQuestion + 1}: ${currentQ.question}`);
}

// ============================================
// Step 4: Build the buzzer with a keyboard event
// ============================================
function handleBuzz(event) {
    // Check if Space key is pressed
    if (event.key === " ") {
        // Prevent default scrolling behavior
        event.preventDefault();
        
        if (!hasBuzzed) {
            hasBuzzed = true;
            
            // Update status box
            buzzStatus.textContent = 'You buzzed in!';
            buzzStatus.className = 'display-box buzzed';
            
            // Start the 10-second countdown timer
            startCountdown();
            
            // Step 7: Remove the buzzer listener to lock it
            document.removeEventListener('keydown', handleBuzz);
            
            console.log('Player buzzed in! Timer started.');
        }
    }
}

// Add the buzzer listener on page load
document.addEventListener('keydown', handleBuzz);

// ============================================
// Step 5: Build the countdown timer
// ============================================
function startCountdown() {
    timeLeft = 10;
    timerDisplay.textContent = `Timer: ${timeLeft}`;
    
    countdownInterval = setInterval(function() {
        timeLeft--;
        timerDisplay.textContent = `Timer: ${timeLeft}`;
        
        if (timeLeft <= 0) {
            clearInterval(countdownInterval);
            countdownInterval = null;
            timerDisplay.textContent = 'Time is up! Moving on.';
            
            console.log('Time is up! Moving to next question.');
            
            // Automatically move to next question after 2 seconds
            setTimeout(function() {
                nextQuestion();
            }, 2000);
        }
    }, 1000);
}

// ============================================
// Step 6: Handle answer submission with event delegation
// ============================================
answerArea.addEventListener('click', function(event) {
    // Use event.target to detect if Submit button was clicked
    if (event.target === submitBtn) {
        checkAnswer();
    }
});

function checkAnswer() {
    if (!hasBuzzed) {
        feedback.textContent = 'Please buzz in first by pressing Space!';
        feedback.className = 'feedback incorrect';
        return;
    }
    
    const userAnswer = answerInput.value.trim();
    const correctAnswer = triviaQuestions[currentQuestion].answer;
    
    // Compare case-insensitive
    if (userAnswer.toLowerCase() === correctAnswer.toLowerCase()) {
        // Correct answer
        feedback.textContent = 'Correct! Well done!';
        feedback.className = 'feedback correct';
        score++;
        scoreDisplay.textContent = `Score: ${score}`;
        
        // Stop the timer
        if (countdownInterval) {
            clearInterval(countdownInterval);
            countdownInterval = null;
        }
        
        console.log('Correct answer! Score updated.');
    } else {
        // Incorrect answer
        feedback.textContent = `Incorrect. The correct answer was: ${correctAnswer}`;
        feedback.className = 'feedback incorrect';
        
        // Stop the timer
        if (countdownInterval) {
            clearInterval(countdownInterval);
            countdownInterval = null;
        }
        
        console.log('Incorrect answer.');
    }
}

// ============================================
// Step 8: Move to the next question
// ============================================
function nextQuestion() {
    // Stop the timer if running
    if (countdownInterval) {
        clearInterval(countdownInterval);
        countdownInterval = null;
    }
    
    // Increment currentQuestion
    currentQuestion++;
    
    // Loop back to 0 at the end of the array
    if (currentQuestion >= triviaQuestions.length) {
        currentQuestion = 0;
    }
    
    // Call displayQuestion()
    displayQuestion();
    
    // Re-attach the buzzer listener
    document.addEventListener('keydown', handleBuzz);
    
    // Reset the status box and timer display (done in displayQuestion)
    
    console.log(`Moved to question ${currentQuestion + 1}`);
}

// Add event listener to Next Question button
nextQuestionBtn.addEventListener('click', nextQuestion);

// ============================================
// Initialize on page load
// ============================================
// Call displayQuestion once when the page loads
displayQuestion();

console.log('Trivia Buzzer Board initialized!');
console.log('Press Space to buzz in!');
