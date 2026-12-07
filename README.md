# Ex.05 Restaurant Website
# Date:07-12-2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
~~~
<!DOCTYPE html>
<html>
<head>
<title>Food Menu</title>
<style>
body { font-family: Arial; background: #f8f8f8; margin: 0; padding: 20px; }
h1 { text-align: center; }
.menu {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  max-width: 1000px;
  margin: auto;
}
.card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  text-align: center;
  padding-bottom: 15px;
}
.card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}
.card h2 { margin: 10px 0 5px; }
.card p { color: #555; padding: 0 10px; }
.price { font-weight: bold; color: green; font-size: 18px; }
button {
  background: #ff5722;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 20px;
  cursor: pointer;
  margin-top: 10px;
}
</style>
</head>
<body>
<h1>🍔 Our Menu</h1>
<div class="menu">
{% for item in items %}
<div class="card">
{% if item.image_url %}
<img src="{{ item.image_url }}" alt="{{ item.name }}">
{% endif %}
<h2>{{ item.name }}</h2>
<p>{{ item.description }}</p>
<p class="price">₹{{ item.price }}</p>
<button>Order Now</button>
</div>
{% endfor %}
</div>
</body>
</html>
~~~
# OUTPUT:
<img width="1867" height="1052" alt="Screenshot 2026-12-07 142421" src="https://github.com/user-attachments/assets/e40d1f73-6563-4312-a0c7-bede5a14d22c" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
