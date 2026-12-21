# Lab 3 - Experiment 1: Expanding Cards
**Name:** Balanjaneya Manikanta Kilari  
**Registration No:** 24BCA7086  

## 1. HTML Source Code (`index.html`)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab 3 Experiment 1</title>
    <link rel="stylesheet" href="styleslab-5.css">
</head>
<body>
    <div class="container">
        <div class="panel active" style="background-image: url('[https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800](https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800)');">
            <h3>Explore The World</h3>
        </div>
        <div class="panel" style="background-image: url('[https://images.unsplash.com/photo-1519681393784-d120267933ba?w=800](https://images.unsplash.com/photo-1519681393784-d120267933ba?w=800)');">
            <h3>Wild Forest</h3>
        </div>
        <div class="panel" style="background-image: url('[https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800](https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800)');">
            <h3>Sunny Beach</h3>
        </div>
        <div class="panel" style="background-image: url('[https://images.unsplash.com/photo-1499856871958-5b9627545d1a?w=800](https://images.unsplash.com/photo-1499856871958-5b9627545d1a?w=800)');">
            <h3>City Lights</h3>
        </div>
        <div class="panel" style="background-image: url('[https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800](https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800)');">
            <h3>Mountains View</h3>
        </div>
    </div>
    <script src="javascriptlab-5.js"></script>
</body>
</html>
```

## 2. CSS Source Code (`styleslab-5.css`)
```css
body {
    font-family: 'Muli', sans-serif;
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100vh;
    overflow: hidden;
    margin: 0;
  }
  
  .container {
    display: flex;
    width: 90vw;
  }
  
  .panel {
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    height: 80vh;
    border-radius: 50px;
    color: #fff;
    cursor: pointer;
    flex: 0.5;
    margin: 10px;
    position: relative;
    -webkit-transition: all 700ms ease-in;
  }
  
  .panel h3 {
    font-size: 24px;
    position: absolute;
    bottom: 20px;
    left: 20px;
    margin: 0;
    opacity: 0;
  }
  
  .panel.active {
    flex: 5;
  }
  
  .panel.active h3 {
    opacity: 1;
    transition: opacity 0.3s ease-in 0.4s;
  }
```

## 3. JavaScript Source Code (`javascriptlab-5.js`)
```javascript
const panels = document.querySelectorAll('.panel')

panels.forEach(panel => {
    panel.addEventListener('click', () => {
        removeActiveClasses()
        panel.classList.add('active')
    })
})

function removeActiveClasses() {
    panels.forEach(panel => {
        panel.classList.remove('active')
    })
}
```

## 4. Output
<img width="1867" height="932" alt="image" src="https://github.com/user-attachments/assets/d968535a-5ac8-4f0c-b760-7cef94d2c995" />
<img width="1895" height="940" alt="image" src="https://github.com/user-attachments/assets/e4c7d540-d3d3-4430-a69d-f2058b978cbc" />

