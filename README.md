# Ex09 Event Registration Web Application
## Date:09/12/2026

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
Login registration 1

index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-registraion" ><img class="s" src="img/s-1.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="div" ></div>
<div class="text-wrapper" >LOGIN</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Game zone</div>
<div class="text-wrapper-3" >REGISTER</div></div>
</body>
</html>

style.css

.login-registraion {
  background-color: #43c6fa;
  width: 100%;
  min-width: 728px;
  min-height: 1049px;
  position: relative;
}

.login-registraion .s {
  position: absolute;
  top: 0;
  left: 0;
  width: 728px;
  height: 144px;
  aspect-ratio: 5.07;
  object-fit: cover;
}

.login-registraion .rectangle {
  position: absolute;
  top: 367px;
  left: 125px;
  width: 482px;
  height: 553px;
}

.login-registraion .div {
  position: absolute;
  top: 489px;
  left: 187px;
  width: 362px;
  height: 72px;
  background-color: #3bc1f6;
}

.login-registraion .text-wrapper {
  position: absolute;
  top: 501px;
  left: 219px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #125663;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registraion .rectangle-2 {
  position: absolute;
  top: 621px;
  left: 187px;
  width: 362px;
  height: 76px;
  background-color: #43c6fa;
}

.login-registraion .text-wrapper-2 {
  position: absolute;
  top: 213px;
  left: 137px;
  width: 419px;
  font-family: "Luxurious Roman-Regular", Helvetica;
  font-weight: 400;
  color: #062354;
  font-size: 64px;
  letter-spacing: 5.76px;
  line-height: normal;
}

.login-registraion .text-wrapper-3 {
  position: absolute;
  top: 635px;
  left: 219px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #085077;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

```
```
Login registration 2

index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-registration" ><div class="text-wrapper" >GAME CATEGORIES</div>
<div class="div" >*</div>
<div class="text-wrapper-2" >*</div>
<div class="text-wrapper-3" >*</div>
<div class="text-wrapper-4" >*</div>
<div class="text-wrapper-5" >*</div>
<div class="text-wrapper-6" >*</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-7" >VOLLEY BALL</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-8" >ACTION</div>
<div class="text-wrapper-9" >FOOT BALL</div>
<div class="text-wrapper-10" >PUZZLE</div>
<div class="text-wrapper-11" >RACING</div>
<div class="text-wrapper-12" >BATTLE ROYALE</div>
<p class="p" >PICK WHAT YOU WANT TO PLAY</p></div>
</body>
</html>

style.css

.login-registration {
  background-color: #54c3f6;
  width: 100%;
  min-width: 728px;
  min-height: 1049px;
  position: relative;
}

.login-registration .text-wrapper {
  position: absolute;
  top: 79px;
  left: 76px;
  width: 516px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #093d55;
  font-size: 50px;
  letter-spacing: 4.5px;
  line-height: normal;
}

.login-registration .div {
  top: 270px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-2 {
  top: 378px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-3 {
  top: 494px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-4 {
  top: 609px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-5 {
  top: 702px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-6 {
  top: 813px;
  position: absolute;
  left: 111px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .rectangle {
  top: 267px;
  height: 78px;
  background-color: #095477;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .rectangle-2 {
  top: 378px;
  height: 74px;
  background-color: #0f507e;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .text-wrapper-7 {
  position: absolute;
  top: 398px;
  left: 184px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .rectangle-3 {
  top: 478px;
  height: 86px;
  background-color: #18537d;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .rectangle-4 {
  top: 592px;
  height: 79px;
  background-color: #234973;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .rectangle-5 {
  top: 702px;
  height: 78px;
  background-color: #1c4970;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .rectangle-6 {
  top: 812px;
  height: 83px;
  background-color: #1f4e6f;
  position: absolute;
  left: 131px;
  width: 461px;
}

.login-registration .text-wrapper-8 {
  position: absolute;
  top: 829px;
  left: 174px;
  width: 155px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-9 {
  position: absolute;
  top: 285px;
  left: 184px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-10 {
  position: absolute;
  top: 504px;
  left: 184px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-11 {
  position: absolute;
  top: 606px;
  left: 184px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .text-wrapper-12 {
  position: absolute;
  top: 726px;
  left: 174px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .p {
  position: absolute;
  top: 156px;
  left: 76px;
  font-family: "Joti One-Regular", Helvetica;
  font-weight: 400;
  color: #042740;
  font-size: 32px;
  letter-spacing: 2.88px;
  line-height: normal;
}
```
```
Login registration 3

index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-registration" ><div class="text-wrapper" >LOGIN</div>
<div class="div" >Welcome back,player</div>
<div class="text-wrapper-2" >user name or email</div>
<div class="rectangle" ></div>
<div class="text-wrapper-3" >Enter your username</div>
<div class="text-wrapper-4" >password</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-5" >Enter your password</div>
<div class="text-wrapper-6" >Forgot password?</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-7" >LOGIN</div>
<div class="text-wrapper-8" >New here? Register</div></div>
</body>
</html>

style.css

.login-registration {
  background-color: #51c0f3;
  overflow: hidden;
  width: 100%;
  min-width: 728px;
  min-height: 1049px;
  position: relative;
}

.login-registration .text-wrapper {
  position: absolute;
  top: 75px;
  left: 76px;
  width: 367px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #0c3d5b;
  font-size: 64px;
  letter-spacing: 5.76px;
  line-height: normal;
  white-space: nowrap;
}

.login-registration .div {
  position: absolute;
  top: 174px;
  left: 76px;
  width: 707px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 3.24px;
  line-height: normal;
}

.login-registration .text-wrapper-2 {
  position: absolute;
  top: 274px;
  left: 82px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

.login-registration .rectangle {
  top: 314px;
  width: 563px;
  height: 103px;
  background-color: #1b6085;
  position: absolute;
  left: 82px;
}

.login-registration .text-wrapper-3 {
  top: 351px;
  position: absolute;
  left: 122px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

.login-registration .text-wrapper-4 {
  position: absolute;
  top: 477px;
  left: 100px;
  width: 158px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

.login-registration .rectangle-2 {
  top: 525px;
  width: 564px;
  height: 104px;
  background-color: #195a7d;
  position: absolute;
  left: 82px;
}

.login-registration .text-wrapper-5 {
  top: 563px;
  position: absolute;
  left: 122px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

.login-registration .text-wrapper-6 {
  position: absolute;
  top: 655px;
  left: 417px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

.login-registration .rectangle-3 {
  top: 895px;
  width: 563px;
  height: 103px;
  background-color: #163c4c;
  position: absolute;
  left: 82px;
}

.login-registration .text-wrapper-7 {
  position: absolute;
  top: 923px;
  left: 290px;
  width: 127px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 3.6px;
  line-height: normal;
}

.login-registration .text-wrapper-8 {
  position: absolute;
  top: 1009px;
  left: 227px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 2.16px;
  line-height: normal;
}

```

## OUTPUT:
![alt text](<Screenshot (45).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
