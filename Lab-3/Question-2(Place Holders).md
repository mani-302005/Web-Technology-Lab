# Lab 3 - Experiment 2: Content Placeholder
**Name:** Balanjaneya Manikanta Kilari  
**Registration No:** 24BCA7086  

## 1. HTML Source Code (`index.html`)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Content Placeholder</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="card">
    <div class="card-header animated-bg" id="header">&nbsp;</div>

    <div class="card-content">
      <h3 class="card-title animated-bg animated-bg-text" id="title">&nbsp;</h3>
      <p class="card-excerpt" id="excerpt">
        &nbsp;
        <span class="animated-bg animated-bg-text">&nbsp;</span>
        <span class="animated-bg animated-bg-text">&nbsp;</span>
        <span class="animated-bg animated-bg-text">&nbsp;</span>
      </p>
      <div class="author">
        <div class="profile-img animated-bg" id="profile_img">&nbsp;</div>
        <div class="author-info">
          <strong class="animated-bg animated-bg-text" id="name">&nbsp;</strong>
          <small class="animated-bg animated-bg-text" id="date">&nbsp;</small>
        </div>
      </div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

## 2. CSS Source Code (`style.css`)
```css
@import url('[https://googleapis.com](https://googleapis.com)');

* { box-sizing: border-box; }

body {
  background-color: #ecf0f1;
  font-family: 'Roboto', sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  overflow: hidden;
  margin: 0;
}

img { max-width: 100%; }

.card {
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
  border-radius: 10px;
  overflow: hidden;
  width: 350px;
}

.card-header { height: 200px; }
.card-header img { object-fit: cover; height: 100%; width: 100%; }
.card-content { background-color: #fff; padding: 30px; }
.card-title { height: 20px; margin: 0; }
.card-excerpt { color: #777; margin: 10px 0 20px; }

.author { display: flex; }
.profile-img { border-radius: 50%; overflow: hidden; height: 40px; width: 40px; }
.author-info { display: flex; flex-direction: column; justify-content: space-around; margin-left: 10px; width: 100.0px; }
.author-info small { color: #aaa; margin-top: 5px; }

.animated-bg {
  background-image: linear-gradient(to right, #f6f7f8 0%, #edeef1 10%, #f6f7f8 20%, #f6f7f8 100%);
  background-size: 200% 100%;
  animation: bgPos 1s linear infinite;
}

.animated-bg-text { border-radius: 50px; display: inline-block; margin: 0; height: 10.0px; width: 100%; }

@keyframes bgPos {
  0% { background-position: 50% 0; }
  100% { background-position: -150% 0; }
}
```

## 3. JavaScript Source Code (`script.js`)
```javascript
const header = document.getElementById('header')
const title = document.getElementById('title')
const excerpt = document.getElementById('excerpt')
const profile_img = document.getElementById('profile_img')
const name = document.getElementById('name')
const date = document.getElementById('date')

const animated_bgs = document.querySelectorAll('.animated-bg')
const animated_bg_texts = document.querySelectorAll('.animated-bg-text')

setTimeout(getData, 2500)

function getData() {
  header.innerHTML =
    '<img src="[https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRdzZJRdH_DOW24_JKklXYwAUriBgK6xPJ4wBfUrItocg&s](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRdzZJRdH_DOW24_JKklXYwAUriBgK6xPJ4wBfUrItocg&s)" alt="" />'
  title.innerHTML = 'Lorem ipsum dolor sit amet'
  excerpt.innerHTML =
    'Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolore perferendis'
  profile_img.innerHTML =
    '<img src="[https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTyh9ZR7j2Oi5JHGSIe2mt2cgeVlwQb4mXg3kXIaPgEJQ&s=10](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTyh9ZR7j2Oi5JHGSIe2mt2cgeVlwQb4mXg3kXIaPgEJQ&s=10)" alt="" />'
  name.innerHTML = 'John Doe'
  date.innerHTML = 'Oct 08, 2020'

  animated_bgs.forEach((bg) => bg.classList.remove('animated-bg'))
  animated_bg_texts.forEach((bg) => bg.classList.remove('animated-bg-text'))
}
```

## 4. Output
<img width="655" height="549" alt="image" src="https://github.com/user-attachments/assets/b21e2160-4706-4613-bfde-258e59b49ef6" />
<img width="1334" height="672" alt="image" src="https://github.com/user-attachments/assets/13e9f844-cf05-413f-9688-45b26eeff609" />
