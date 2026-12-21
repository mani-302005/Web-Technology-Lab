# Web-Technology-Lab
# Lab-2 Question 1
**Name:** Balanjaneya Manikanta Kilari  
**Registration No:** 24BCA7086  

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Form</title>
    <!-- DELETE THE SPACES AROUND THE DOTS IN BOTH LINKS BELOW -->
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Poppins', sans-serif;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(45deg, #40c9ff, #e81cff);
        }

        .login-card {
            background: #ffffff;
            width: 390px;
            padding: 45px 40px 35px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .login-card h2 {
            text-align: center;
            font-size: 30px;
            font-weight: 700;
            color: #333333;
            margin-bottom: 35px;
        }

        .input-group {
            margin-bottom: 22px;
        }

        .input-group label {
            display: block;
            font-size: 13px;
            color: #333333;
            margin-bottom: 6px;
        }

        .input-wrapper {
            display: flex;
            align-items: center;
            border-bottom: 2px solid #d9d9d9;
            padding-bottom: 8px;
        }

        .input-wrapper i {
            color: #adadad;
            font-size: 16px;
            margin-right: 10px;
            width: 18px;
            text-align: center;
        }

        .input-wrapper input {
            border: none;
            outline: none;
            width: 100%;
            font-size: 14px;
            color: #333333;
        }

        .input-wrapper input::placeholder {
            color: #adadad;
        }

        .forgot-link {
            text-align: right;
            margin-top: -12px;
            margin-bottom: 25px;
        }

        .forgot-link a {
            font-size: 12px;
            color: #666666;
            text-decoration: none;
        }

        .forgot-link a:hover {
            color: #a64bf4;
        }

        .btn-login {
            width: 100%;
            height: 45px;
            border: none;
            border-radius: 25px;
            background: linear-gradient(to right, #00dbde, #fc00ff);
            color: #ffffff;
            font-size: 14px;
            font-weight: 600;
            letter-spacing: 1px;
            cursor: pointer;
            transition: opacity 0.3s ease;
        }

        .btn-login:hover {
            opacity: 0.9;
        }

        .social-section {
            text-align: center;
            margin-top: 35px;
        }

        .social-section p {
            font-size: 13px;
            color: #666666;
            margin-bottom: 15px;
        }

        .social-icons {
            display: flex;
            justify-content: center;
            gap: 12px;
        }

        .social-icons a {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #ffffff;
            font-size: 18px;
            text-decoration: none;
            transition: transform 0.2s ease;
        }

        .social-icons a:hover {
            transform: scale(1.08);
        }

        .fb { background-color: #3b5998; }
        .tw { background-color: #1da1f2; }
        .gg { background-color: #ea4335; }

        .signup-section {
            text-align: center;
            margin-top: 55px;
        }

        .signup-section p {
            font-size: 13px;
            color: #666666;
            margin-bottom: 10px;
        }

        .signup-section a {
            font-size: 13px;
            font-weight: 600;
            color: #333333;
            text-decoration: none;
        }

        .signup-section a:hover {
            color: #a64bf4;
        }
    </style>
</head>
<body>

    <div class="login-card">
        <h2>Login</h2>
        <form action="#">
            <div class="input-group">
                <label for="username">Username</label>
                <div class="input-wrapper">
                    <i class="fa fa-user-o" aria-hidden="true"></i>
                    <input type="text" id="username" placeholder="Type your username" required>
                </div>
            </div>

            <div class="input-group">
                <label for="password">Password</label>
                <div class="input-wrapper">
                    <i class="fa fa-lock" aria-hidden="true"></i>
                    <input type="password" id="password" placeholder="Type your password" required>
                </div>
            </div>

            <div class="forgot-link">
                <a href="#">Forgot password?</a>
            </div>

            <button type="submit" class="btn-login">LOGIN</button>
        </form>

        <div class="social-section">
            <p>Or Sign Up Using</p>
            <div class="social-icons">
                <a href="#" class="fb"><i class="fa fa-facebook" aria-hidden="true"></i></a>
                <a href="#" class="tw"><i class="fa fa-twitter" aria-hidden="true"></i></a>
                <a href="#" class="gg"><i class="fa fa-google" aria-hidden="true"></i></a>
            </div>
        </div>

        <div class="signup-section">
            <p>Or Sign Up Using</p>
            <a href="#">SIGN UP</a>
        </div>
    </div>

</body>
</html>

##OUTPUT
[LAB-2 Login Form Output.pdf](https://github.com/user-attachments/files/36288984/LAB-2.Login.Form.Output.pdf)
