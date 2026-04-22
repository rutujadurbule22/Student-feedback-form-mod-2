# Student-feedback-form-mod-2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Student Feedback Form</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
    body {
        font-family: Arial, sans-serif;
        background: linear-gradient(to right, #8e2de2, #4a00e0);
        margin: 0;
        padding: 0;
    }
    .form-container {
        width: 480px;
        margin: 40px auto;
        background: white;
        padding: 25px;
        border-radius: 12px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }
    h2 {
        text-align: center;
        margin-bottom: 20px;
    }
    fieldset {
        border: 2px solid #ddd;
        border-radius: 10px;
        padding: 15px;
        margin-top: 15px;
    }
    legend {
        font-weight: bold;
        padding: 0 10px;
        color: #4a00e0;
    }
    label {
        font-weight: bold;
        display: block;
        margin-top: 10px;
    }
    input, textarea, select {
        width: 100%;
        padding: 10px;
        margin-top: 5px;
        border-radius: 6px;
        border: 1px solid #ccc;
        font-size: 14px;
    }
    textarea {
        resize: none;
    }
    .radio-group {
        margin-top: 8px;
    }
    .radio-group input {
        width: auto;
        margin-right: 5px;
    }
    .range-container {
        margin-top: 10px;
    }
    input[type="range"] {
        width: 100%;
    }
    .range-labels {
        display: flex;
        justify-content: space-between;
        font-size: 12px;
    }
    button {
        width: 100%;
        margin-top: 20px;
        padding: 12px;
        background: #4a00e0;
        color: white;
        border: none;
        border-radius: 8px;
        font-size: 16px;
        cursor: pointer;
    }
    button:hover {
        background: #3200a8;
    }
</style>
</head>
<body>
<div class="form-container">
    <h2>Student Feedback Form</h2>
    <form>
        <!-- Student Section -->
        <fieldset>
            <legend>Student Details</legend>
            <label>Student Name</label>
            <input type="text" required>
            <label>USN Number</label>
            <input type="text" placeholder="Enter your USN" required>
            <!-- Email Field -->
            <label>Email</label>
            <input type="email" placeholder="Enter your email" required>
            <label>Section</label>
            <select required>
                <option value="">Select Section</option>
                <option>A</option>
                <option>B</option>
                <option>C</option>
                <option>D</option>
            </select></fieldset>
        <!-- Course Section -->
        <fieldset>
            <legend>Course Details</legend>
<label>Course Name</label>
<select required>
    <option value="">Select Subject</option>
    <option>Chemistry for Engineering</option>
    <option>Engineering Chemistry Lab</option>
    <option>SMP</option>
    <option>Web Designing</option>
    <option>ICLA</option>
    <option>Electrical Engineering</option>
    <option>LLC</option></select>
            <label>Course Difficulty</label>
            <div class="radio-group">
                <input type="radio" name="difficulty" required> Easy<br>
                <input type="radio" name="difficulty"> Moderate<br>
                <input type="radio" name="difficulty"> Difficult
            </div></fieldset>
        <!-- Feedback Section -->
        <fieldset>
            <legend>Feedback</legend>
            <label>1. Would you recommend this course?</label>
            <div class="radio-group">
                <input type="radio" name="recommend" required> Yes
                <input type="radio" name="recommend"> No
            </div>
            <label>2. How well was the course content organized?</label>
    <div class="radio-group">
        <input type="radio" name="q2" required> Very Well
        <input type="radio" name="q2"> Well
        <input type="radio" name="q2"> Average
        <input type="radio" name="q2"> Poor
    </div>
    <label>3. How useful were the practical sessions/labs?</label>
    <div class="radio-group">
        <input type="radio" name="q4" required> Very Useful
        <input type="radio" name="q4"> Useful
        <input type="radio" name="q4"> Average
        <input type="radio" name="q4"> Not Useful
    </div>
    <label>Overall Rating (1 to 10)</label>
            <div class="range-container">
                <input type="range" min="1" max="10" required>
                <div class="range-labels">
                    <span>1</span>
                    <span>10</span>
                </div></div>
            <label>Comments / Suggestions</label>
            <textarea rows="4" required></textarea>
        </fieldset>
        <!-- Submit -->
        <button type="submit">Submit Feedback</button>
    </form>
</div>
</body></html>
