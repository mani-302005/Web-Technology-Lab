# Lab-1 Question 2: Build a Simple Student Information Form
**Name:** Balanjaneya Manikanta Kilari  
**Registration No:** 24BCA7086  

## Source Code (`form.html`)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Information Form - 24BCA7086</title>
</head>
<body>

    <h1>Student Information Form</h1>

    <!-- 1. Form element -->
    <form action="#" method="post">
        
        <!-- Grouping form content with <fieldset> and <legend> -->
        <fieldset>
            <legend>Student Details</legend>

            <!-- 2a. Name (text box) -->
            <label for="name">Name:</label><br>
            <input type="text" id="name" name="name" placeholder="Enter your full name" required><br><br>

            <!-- 2b. Email (email input) -->
            <label for="email">Email:</label><br>
            <input type="email" id="email" name="email" placeholder="Enter your email" required><br><br>

            <!-- 2c. Age (number input) -->
            <label for="age">Age:</label><br>
            <input type="number" id="age" name="age" min="15" max="100" placeholder="Enter your age" required><br><br>

            <!-- 2d. Gender (radio buttons: Male, Female, Other) -->
            <label>Gender:</label><br>
            <input type="radio" id="male" name="gender" value="Male" required>
            <label for="male">Male</label><br>
            <input type="radio" id="female" name="gender" value="Female">
            <label for="female">Female</label><br>
            <input type="radio" id="other" name="gender" value="Other">
            <label for="other">Other</label><br><br>

            <!-- 2e. Favourite Subject (dropdown with 3 options) -->
            <label for="subject">Favourite Subject:</label><br>
            <select id="subject" name="subject" required>
                <option value="" disabled selected>-- Select a Subject --</option>
                <option value="Web Technologies">Web Technologies</option>
                <option value="Data Structures">Data Structures and Algorithms</option>
                <option value="Cloud Computing">Cloud Computing</option>
            </select><br><br>

            <!-- 3. Submit and Reset buttons -->
            <input type="submit" value="Submit">
            <input type="reset" value="Reset">

        </fieldset>

    </form>

</body>
</html>
```

## Output
[LAB-1 Form Output.pdf](https://github.com/user-attachments/files/36288090/LAB-1.Form.Output.pdf)
