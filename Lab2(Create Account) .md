# Web-Technology-Lab
# Lab Question 3
**Name:** Balanjaneya Manikanta Kilari  
**Registration No:** 24BCA7086  

## 1. HTML Source Code (`index.html`)
```html
<!-- Paste your index.html code here -->
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Account</title>
    <link rel="stylesheet" href="styleslab-4.css" />
</head>
<body>

    <div class="main-container">
        <form class="signup-form">
            <div class="form-header">
                <h2>Create Account</h2>
            </div>

            <div class="form-body">
                <!-- Row 1: First name & Last name -->
                <div class="form-row">
                    <div class="form-group">
                        <label>First name *</label>
                        <input type="text" placeholder="enter your first name" required>
                    </div>
                    <div class="form-group">
                        <label>Last name</label>
                        <input type="text" placeholder="enter your last name">
                    </div>
                </div>

                <!-- Row 2: Email -->
                <div class="form-row">
                    <div class="form-group full-width">
                        <label>Email*</label>
                        <input type="email" placeholder="enter your email" required>
                    </div>
                </div>

                <!-- Row 3: Password & Confirm Password -->
                <div class="form-row">
                    <div class="form-group">
                        <label>Password *</label>
                        <input type="password" placeholder="enter your password" required>
                    </div>
                    <div class="form-group">
                        <label>Confirm Password *</label>
                        <input type="password" placeholder="enter your password again" required>
                    </div>
                </div>

                <!-- Row 4: Gender & Hobbies -->
                <div class="form-row">
                    <div class="form-group">
                        <label>Gender:</label>
                        <div class="options-group">
                            <label><input type="radio" name="gender" value="male"> Male</label>
                            <label><input type="radio" name="gender" value="female"> Female</label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Hobbies</label>
                        <div class="options-group">
                            <label><input type="checkbox" value="music"> Music</label>
                            <label><input type="checkbox" value="sports"> Sports</label>
                            <label><input type="checkbox" value="travel"> Travel</label>
                            <label><input type="checkbox" value="movies"> Movies</label>
                        </div>
                    </div>
                </div>

                <!-- Row 5: Source of Income & Income -->
                <div class="form-row">
                    <div class="form-group">
                        <label>Source of Income</label>
                        <select>
                            <option value="employed">Employed</option>
                            <option value="self-employed">Self-Employed</option>
                            <option value="student">Student</option>
                            <option value="unemployed">Unemployed</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Income</label>
                        <div class="range-wrapper">
                            <input type="range" min="10" max="100" value="20" oninput="incomeOutput.value = this.value + 'K'">
                            <output id="incomeOutput" class="income-badge">20K</output>
                        </div>
                    </div>
                </div>

                <!-- Row 6: Upload Profile Picture & Age -->
                <div class="form-row">
                    <div class="form-group">
                        <label>Upload Profile Picture</label>
                        <input type="file" class="file-input">
                    </div>
                    <div class="form-group">
                        <label>Age</label>
                        <input type="number" value="18" min="1" max="120">
                    </div>
                </div>

                <!-- Row 7: Bio -->
                <div class="form-row">
                    <div class="form-group full-width">
                        <label>Bio</label>
                        <textarea rows="4"></textarea>
                    </div>
                </div>
            </div>

            <div class="form-footer">
                <button type="submit" class="btn-create">Create</button>
            </div>
        </form>
    </div>

</body>
</html>
'''

## 2. CSS Source Code (`style.css`)
```css
/* Paste your CSS code here */
```
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    background-color: #5b7c8d;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.main-container {
    width: 100%;
    max-width: 650px;
    background-color: #ffffff;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}

.form-header {
    background-color: #eff0f1;
    padding: 20px;
    text-align: center;
    border-bottom: 1px solid #dcdcdc;
}

.form-header h2 {
    color: #666666;
    font-size: 26px;
    font-weight: 600;
}

.form-body {
    padding: 25px 30px;
}

.form-row {
    display: flex;
    gap: 20px;
    margin-bottom: 18px;
}

.form-group {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.form-group.full-width {
    width: 100%;
}

.form-group > label {
    color: #1bba93;
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 6px;
}

input[type="text"],
input[type="email"],
input[type="password"],
input[type="number"],
select,
textarea {
    width: 100%;
    padding: 8px 10px;
    border: 1px solid #cccccc;
    border-radius: 4px;
    font-size: 14px;
    color: #333333;
    outline: none;
}

input::placeholder {
    color: #b3b3b3;
}

.options-group {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 4px;
    font-size: 14px;
    color: #555555;
}

.options-group label {
    display: flex;
    align-items: center;
    gap: 4px;
    cursor: pointer;
}

.range-wrapper {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-top: 4px;
}

.range-wrapper input[type="range"] {
    flex: 1;
    cursor: pointer;
}

.income-badge {
    background-color: #1bba93;
    color: #ffffff;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: bold;
}

.file-input {
    font-size: 13px;
    color: #555555;
    margin-top: 4px;
}

.form-footer {
    background-color: #eff0f1;
    padding: 15px 30px;
    border-top: 1px solid #dcdcdc;
    display: flex;
    justify-content: flex-end;
}

.btn-create {
    background-color: #1bba93;
    color: #ffffff;
    border: none;
    padding: 10px 24px;
    font-size: 15px;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.btn-create:hover {
    background-color: #169c7b;
}
'''
## 3. Output
<!-- Drag and drop your Lab 2 output PDF or screenshot on the line below -->
[LAB-2 Create Account Output.pdf](https://github.com/user-attachments/files/36288476/LAB-2.Create.Account.Output.pdf)
