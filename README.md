# Ex.05 Complex Problem: Restaurant Website
## Date:
30-11-2026
## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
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
<div class="box" ><div class="rectangle" ></div></div>
</body>
</html>
.box {
  width: 298px;
  height: 183px;
}

.box .rectangle {
  position: fixed;
  top: 1955px;
  left: 4084px;
  width: 277px;
  height: 118px;
  background-color: #d9d9d9;
  transform: rotate(14.3deg);
}
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SALEM MESS</title>
    <style>
        body {
            font-family: 'Georgia', serif;
            margin: 0;
            padding: 0;
            background: url('back ground.jpg') no-repeat center center fixed;
            background-size: cover;
            color: #36032b;
        }

        header {
            background-color: rgba(180, 145, 172, 0.8); 
            color: rgb(208, 120, 120);
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-weight: 400;
        }

        header nav ul {
            list-style-type: none;
            padding: 0;
            margin: 0;
        }

        header nav ul li {
            display: inline;
            margin: 0 20px;
        }

        header nav ul li a {
            color: rgb(65, 6, 6);
            text-decoration: none;
        }

        header nav ul li a:hover {
            color: #16a085;
            font-weight: bold;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 20px auto;
            text-align: center;
            background-color: rgba(255, 255, 255, 0.8); 
            padding: 20px;
            border-radius: 15px;
        }

        h2 {
            color: #2980b9;
        }

        footer {
            background-color: rgba(173, 131, 170, 0.9); 
            color: rgb(80, 10, 10);
            text-align: center;
            padding: 15px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
        }

        footer p {
            margin: 0;
        }

        ::-webkit-scrollbar {
            width: 5px;
        }

        ::-webkit-scrollbar-thumb {
            background-color: #16a085;
            border-radius: 10px;
        }
    </style>
</head>

<body>
    <header>
        <h1>SALEM MESS</h1>
        <nav>
            <ul>
                <li><a href="food.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <section class="container">
        <h2>Welcome to Our Restaurant</h2>
        <p>Experience the finest dining with us. Enjoy our delicious menu, excellent service, and a cozy atmosphere.</p>
    </section>

    <footer>
        <div class="container">
            <p>&copy; SALEM MESS </p>
        </div>
    </footer>
</body>

</html>

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MENU - SALEM MESS</title>
    <style>
        body {
            font-family: 'Verdana', sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(to bottom, #f0e5d8, #d9c9b5);
            color: #333;
        }

        header {
            background-color: #340202;
            color: white;
            padding: 20px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        header h1 {
            font-weight: 700;
            letter-spacing: 2px;
        }

        header nav ul {
            list-style-type: none;
            padding: 0;
            margin: 0;
        }

        header nav ul li {
            display: inline;
            margin: 0 15px;
        }

        header nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background-color 0.3s, color 0.3s;
        }

        header nav ul li a:hover {
            background-color: #360311;
            color: #f7f1e3;
        }

        .menu-container {
            width: 90%;
            max-width: 1200px;
            margin: 20px auto 100px auto;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 20px;
        }

        .menu-item {
            width: 28%;
            background: rgba(255, 255, 255, 0.8);
            padding: 15px;
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .menu-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
        }

        .menu-item img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin-bottom: 10px;
        }

        .menu-item h3 {
            margin: 10px 0;
            font-size: 1.2em;
            color: #8e44ad;
        }

        .menu-item p {
            text-align: center;
            font-size: 0.9em;
            color: #555;
        }

        footer {
            background-color: #350304;
            color: white;
            text-align: center;
            padding: 15px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
            box-shadow: 0 -4px 8px rgba(0, 0, 0, 0.2);
        }

        footer p {
            margin: 0;
            font-size: 0.9em;
        }

        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-thumb {
            background-color: #8e44ad;
            border-radius: 10px;
        }
    </style>
</head>

<body>
    <header>
        <h1>OUR MENU</h1>
        <nav>
            <ul>
                <li><a href="food.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <div class="menu-container">
        <div class="menu-item">
            <img src="biryani.jpg" alt="biryani">
            <h3>BIRYANI</h3>
            <p>A vibrant rice dish with mixed vegetables, chicken or mutton, and an egg.</p>
        </div>
        <div class="menu-item">
            <img src="non veg meal.jpg" alt="NON VEG MEALS">
            <h3>NON VEG MEALS</h3>
            <p>Rice with chicken, mutton, fish gravy with rotti and chicken starters.</p>
        </div>
        <div class="menu-item">
            <img src="burger.jpg" alt="Naan">
            <h3>BURGER</h3>
            <p>Soft and fluffy buns stuffed with chicken and cheese.</p>
        </div>
        <div class="menu-item">
            <img src="chicken 65.jpg" alt="chicken65">
            <h3>CHICKEN 65</h3>
            <p>Fresh chicken fried with Indian spices for a crispy delight.</p>
        </div>
        <div class="menu-item">
            <img src="butter chicken.jpg" alt="butterchicken">
            <h3>BUTTER CHICKEN</h3>
            <p>Rich, creamy, and flavorful chicken curry in buttery sauce.</p>
        </div>
        <div class="menu-item">
            <img src="mutton gravy.jpg" alt="mutton">
            <h3>MUTTON GRAVY</h3>
            <p>Mouth-watering mutton curry with aromatic Indian spices.</p>
        </div>
        <div class="menu-item">
            <img src="prawnthokku.jpg" alt="prawnthokku">
            <h3>PRAWNTHOKKU</h3>
            <p>Succulent prawns cooked in a tangy, spicy Indian sauce.</p>
        </div>
        <div class="menu-item">
            <img src="crabsoup.jpg" alt="crabsoup">
            <h3>SOFT DRINK</h3>
            <p>A refreshing and tasty soft drinks for digestion.</p>
        </div>
        <div class="menu-item">
            <img src="attukal soup.jpg" alt="attukalsoup">
            <h3>ATTUKAL SOUP</h3>
            <p>A hearty and flavorful bone soup for a warm beginning.</p>
        </div>
        <div class="menu-item">
            <img src="ice cream.jpg" alt="elaneerpayasam">
            <h3>ICECREAM</h3>
            <p>A cold dessert for fulfilling your delicious meal.</p>
        </div>
        <div class="menu-item">
            <img src="jigrathanda.jpg" alt="jigarthanda">
            <h3>JIGRATHANDA</h3>
            <p>Cool drink after meals.</p>
        </div>
    </div>

    <footer>
        <p>&copy; SALEM MESS</p>
    </footer>
</body>

</html>


```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
