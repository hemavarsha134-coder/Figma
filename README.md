# Ex09 Event Registration Web Application
## Date:20-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><div class="rectangle" ></div>
<div class="text-wrapper" >USERNAME</div>
<div class="div" ></div>
<div class="text-wrapper-2" >USERID</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-3" >EMAILID</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-4" >IDNUMBER</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-5" >SPORTNAME</div></div>
</body>
</html>

.iphone {
  background-image: url(./img/iphone-17-3.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone .rectangle {
  top: 170px;
  height: 34px;
  position: absolute;
  left: 53px;
  width: 172px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper {
  position: absolute;
  top: 175px;
  left: 69px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .div {
  top: 255px;
  height: 35px;
  position: absolute;
  left: 53px;
  width: 172px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper-2 {
  position: absolute;
  top: 258px;
  left: 98px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle-2 {
  top: 345px;
  height: 41px;
  position: absolute;
  left: 53px;
  width: 172px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper-3 {
  position: absolute;
  top: 357px;
  left: 88px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle-3 {
  top: 437px;
  height: 42px;
  position: absolute;
  left: 53px;
  width: 172px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper-4 {
  position: absolute;
  top: 450px;
  left: 79px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle-4 {
  top: 537px;
  height: 42px;
  position: absolute;
  left: 53px;
  width: 172px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper-5 {
  position: absolute;
  top: 543px;
  left: 60px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><div class="text-wrapper" >SPROTS EVENT</div>
<div class="div" >*CRICKET</div>
<div class="text-wrapper-2" >*VOLLEYBALL</div>
<div class="text-wrapper-3" >*FOOTBALL</div>
<div class="text-wrapper-4" >*400</div>
<div class="text-wrapper-5" >*100</div></div>
</body>
</html>

.iphone {
  background-image: url("./img/iphone-17-2.png");
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
}

.iphone [class^="text-wrapper"],
.iphone .div {
  font-family: "Inter-BlackItalic", Helvetica, sans-serif;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .text-wrapper {
  margin-top: 105px;
  margin-left: 78px;
  max-width: 187px;
}

.iphone .div {
  margin-top: 102px;
  margin-left: 60px;
  max-width: 124px;
}

.iphone .text-wrapper-2 {
  margin-top: 47px;
  margin-left: 66px;
  max-width: 175px;
}

.iphone .text-wrapper-3 {
  margin-top: 57px;
  margin-left: 66px;
  max-width: 146px;
}

.iphone .text-wrapper-4 {
  margin-top: 28px;
  margin-left: 66px;
  max-width: 66px;
}

.iphone .text-wrapper-5 {
  margin-top: 65px;
  margin-left: 66px;
  max-width: 62px;
}

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <title>Login Screen</title>
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <main class="iphone">
      <img class="image" src="img/image-1.png" alt="" />
      <img class="img" src="img/image-2.png" alt="" />
      <div class="rectangle" aria-hidden="true"></div>
      <button type="button" class="text-wrapper">LOGIN</button>
    </main>
  </body>
</html>


.iphone {
  position: relative;
  background-image: url("./img/iphone-17-1.png");
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 412px;
  min-height: 856px;
}

.iphone .image {
  position: absolute;
  top: 13px;
  left: 0;
  width: 406px;
  height: 82px;
  object-fit: cover;
}

.iphone .img {
  position: absolute;
  top: 159px;
  left: 62px;
  width: 278px;
  height: 268px;
  object-fit: cover;
}

.iphone .rectangle {
  position: absolute;
  top: 479px;
  left: 138px;
  width: 127px;
  height: 33px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper {
  position: absolute;
  top: 482px;
  left: 164px;
  font-family: "Inter-Black", Helvetica, sans-serif;
  font-weight: 900;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}
```


## OUTPUT:
<img width="1917" height="837" alt="image" src="https://github.com/user-attachments/assets/74b878bd-c413-4059-9fbc-f24e75dba5b8" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
