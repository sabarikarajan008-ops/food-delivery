<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>food delivery</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: #0b1020;
    color: white;
    overflow-x: hidden;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 7%;
    background: #141b30;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #ff9b54;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
}

nav a:hover {
    color: #ff9b54;
}

button {
    border: none;
    cursor: pointer;
    padding: 13px 24px;
    border-radius: 12px;
    font-weight: bold;
    background: linear-gradient(135deg,#ff7b54,#ffbd69);
    color: #171525;
    transition: .3s;
}

button:hover {
    transform: translateY(-4px) scale(1.04);
    box-shadow: 0 10px 25px #ff7b5460;
}

/* HERO */

.hero {
    min-height: 520px;
    padding: 90px 8%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 35px;
    background: radial-gradient(circle at 75% 40%,#343b6b,#0b1020 60%);
}

.hero-content {
    max-width: 550px;
}

.hero h1 {
    font-size: clamp(40px,6vw,65px);
    line-height: 1.1;
}

.hero h1 span {
    color: #ff9b54;
}

.hero p {
    margin: 22px 0;
    color: #c5c9dc;
    line-height: 1.8;
}

.hero-art {
    font-size: 150px;
    animation: float 3s ease-in-out infinite;
    filter: drop-shadow(0 20px 25px #ff9b5460);
}

@keyframes float {
    0%,100% {transform: translateY(0) rotate(-5deg);}
    50% {transform: translateY(-25px) rotate(5deg);}
}

/* SECTION */

section {
    padding: 65px 7%;
}

.section-title {
    font-size: 34px;
    text-align: center;
    margin-bottom: 35px;
}

.section-title span {
    color: #ff9b54;
}

/* FOOD CARDS */

.food-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 25px;
}

.food-card {
    background: linear-gradient(145deg,#202b48,#11182b);
    border: 1px solid #343e60;
    padding: 22px;
    border-radius: 22px;
    text-align: center;
    transition: .4s;
    transform-style: preserve-3d;
}

.food-card:hover {
    transform: perspective(800px) rotateY(8deg) translateY(-12px);
    box-shadow: 0 20px 40px #0008;
}

.food-image {
    font-size: 85px;
    padding: 15px;
    animation: float 4s infinite;
}

.food-card h3 {
    margin: 12px 0;
}

.food-card p {
    color: #ffbd69;
    margin-bottom: 15px;
}

/* SIGN IN */

.signin-area {
    display: flex;
    justify-content: center;
    align-items: center;
    background: #11182b;
}

.signin {
    width: 100%;
    max-width: 430px;
    padding: 35px;
    background: linear-gradient(145deg,#283657,#12192b);
    border-radius: 25px;
    box-shadow: 15px 15px 35px #050814,
                -8px -8px 25px #263251;
    text-align: center;
}

.signin h2 {
    color: #ffbd69;
    margin-bottom: 25px;
}

.signin input {
    width: 100%;
    padding: 15px;
    margin: 10px 0;
    border-radius: 10px;
    border: 1px solid #485579;
    background: #0b1020;
    color: white;
    outline: none;
}

.signin button {
    width: 100%;
    margin-top: 15px;
}

#loginMessage {
    margin-top: 15px;
    color: #ffbd69;
}

/* 3D NETWORK MAP */

.map-section {
    background: #0b1020;
}

.map-container {
    position: relative;
    max-width: 1000px;
    height: 420px;
    margin: auto;
    overflow: hidden;
    border-radius: 25px;
    background:
        radial-gradient(circle at 50% 50%,#253d60,#101a31 70%);
    border: 1px solid #405276;
    box-shadow: 0 20px 50px #0008;
    perspective: 900px;
}

.map-grid {
    position: absolute;
    inset: -50%;
    background-image:
        linear-gradient(#6c9ac322 1px,transparent 1px),
        linear-gradient(90deg,#6c9ac322 1px,transparent 1px);
    background-size: 40px 40px;
    transform: rotateX(60deg) scale(1.3);
}

.network {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
}

.network line {
    stroke: #53dfff;
    stroke-width: 2;
    stroke-dasharray: 7 8;
    animation: travel 2s linear infinite;
}

@keyframes travel {
    to {stroke-dashoffset: -30;}
}

.map-point {
    fill: #ffbd69;
    stroke: white;
    stroke-width: 2;
    filter: drop-shadow(0 0 8px #ff9b54);
    animation: pulse 1.5s infinite alternate;
}

@keyframes pulse {
    to {r: 10; opacity: .6;}
}

.map-label {
    position: absolute;
    color: white;
    font-size: 13px;
    background: #182744cc;
    padding: 7px 10px;
    border-radius: 8px;
}

.aroma {
    position: absolute;
    font-size: 25px;
    animation: smell 3s infinite ease-in-out;
}

@keyframes smell {
    0% {transform: translateY(20px) scale(.7);opacity: 0;}
    50% {opacity: 1;}
    100% {transform: translateY(-60px) scale(1.4);opacity: 0;}
}

/* DELIVERY CHARACTER */

.delivery-section {
    background: linear-gradient(135deg,#171d37,#302347);
    text-align: center;
}

.delivery-box {
    max-width: 700px;
    margin: auto;
    padding: 35px;
    border: 1px solid #555278;
    border-radius: 25px;
    background: #11182bdc;
}

.character {
    font-size: 110px;
    margin: 20px;
    display: inline-block;
    animation: characterFloat 2s infinite ease-in-out;
}

@keyframes characterFloat {
    0%,100% {transform: translateY(0);}
    50% {transform: translateY(-12px);}
}

#reaction {
    color: #ffbd69;
    font-size: 23px;
    font-weight: bold;
    min-height: 60px;
    margin: 15px;
}

#deliveryStatus {
    color: #b9c5df;
    margin-bottom: 20px;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 25px;
    background: #080d19;
    color: #8995b4;
}

@media(max-width:700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }
    nav a {
        margin: 8px;
    }
    .hero {
        flex-direction: column;
        text-align: center;
    }
    .hero-art {
        font-size: 100px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🍔 AnimeEats 3D</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#food">Food</a>
        <a href="#map">3D Map</a>
        <a href="#signin">Account</a>
    </nav>
</header>

<!-- HOME -->

<div class="hero" id="home">
    <div class="hero-content">
        <h1>Food With <span>Anime Magic!</span></h1>
        <p>
            Experience next-generation food delivery.
            Explore delicious food, animated anime delivery
            characters and a futuristic 3D delivery network.
        </p>
        <button onclick="document.getElementById('food').scrollIntoView({behavior:'smooth'})">
            Explore Food 🍕
        </button>
    </div>
    <div class="hero-art">🍱</div>
</div>

<!-- FOOD -->

<section id="food">
    <h2 class="section-title">Explore <span>Our Menu</span></h2>
    <div class="food-grid" id="foodGrid"></div>
</section>

<!-- SIGN IN -->

<section class="signin-area" id="signin">
    <div class="signin">
        <h2>✨ 3D Anime Account</h2>
        <p>Welcome to AnimeEats!</p>

        <input id="username" placeholder="Enter your account name">
        <input id="email" type="email" placeholder="Enter your email">
        <input id="password" type="password" placeholder="Enter password">

        <button onclick="login()">SIGN IN 🚀</button>
        <div id="loginMessage"></div>
    </div>
</section>

<!-- MAP -->

<section class="map-section" id="map">
    <h2 class="section-title">Live <span>3D Delivery Network</span></h2>

    <div class="map-container">
        <div class="map-grid"></div>

        <svg class="network" viewBox="0 0 1000 420"
             preserveAspectRatio="none">

            <line x1="100" y1="290" x2="350" y2="100"/>
            <line x1="350" y1="100" x2="600" y2="250"/>
            <line x1="600" y1="250" x2="850" y2="100"/>
            <line x1="350" y1="100" x2="850" y2="100"/>
            <line x1="100" y1="290" x2="600" y2="250"/>
            <line x1="600" y1="250" x2="850" y2="350"/>

            <circle class="map-point" cx="100" cy="290" r="8"/>
            <circle class="map-point" cx="350" cy="100" r="8"/>
            <circle class="map-point" cx="600" cy="250" r="8"/>
            <circle class="map-point" cx="850" cy="100" r="8"/>
            <circle class="map-point" cx="850" cy="350" r="8"/>
        </svg>

        <div class="map-label" style="left:5%;top:72%">Restaurant</div>
        <div class="map-label" style="left:30%;top:12%">Food Hub</div>
        <div class="map-label" style="left:56%;top:60%">Delivery Point</div>
        <div class="map-label" style="left:78%;top:12%">City Center</div>
        <div class="map-label" style="left:78%;top:80%">Your Location</div>

        <div class="aroma" style="left:9%;top:55%">♨️</div>
        <div class="aroma" style="left:34%;top:10%;animation-delay:1s">♨️</div>
        <div class="aroma" style="left:61%;top:55%;animation-delay:2s">♨️</div>
        <div class="aroma" style="left:83%;top:20%;animation-delay:.5s">♨️</div>
    </div>

    <p style="text-align:center;margin-top:20px;color:#aebbd9">
        ✨ Glowing delivery connections • Animated food aroma effects
        • Network visualization
    </p>
</section>

<!-- ANIME DELIVERY -->

<section class="delivery-section">
    <h2 class="section-title">Your <span>Anime Delivery Partner</span></h2>

    <div class="delivery-box">

        <div id="character" class="character">🧑🏻‍🍳</div>

        <div id="reaction">
            Your anime delivery partner is waiting!
        </div>

        <p id="deliveryStatus">
            Click below to experience your delivery animation.
        </p>

        <button onclick="deliverFood()">
            FOOD ARRIVED! 🍱
        </button>
    </div>
</section>

<footer>
    © 2026 AnimeEats 3D | Food Delivery With Anime Magic ✨
</footer>

<script>

// FOOD DATA - JSON STYLE

const foods = [
    {name:"Pizza",price:199,emoji:"🍕"},
    {name:"Burger",price:149,emoji:"🍔"},
    {name:"Biryani",price:220,emoji:"🍛"},
    {name:"Noodles",price:120,emoji:"🍜"},
    {name:"Sushi",price:280,emoji:"🍣"},
    {name:"Ice Cream",price:99,emoji:"🍨"}
];

let selectedFood = "Food";

// DISPLAY FOOD

const foodGrid = document.getElementById("foodGrid");

foods.forEach(food => {
    foodGrid.innerHTML += `
        <div class="food-card">
            <div class="food-image">${food.emoji}</div>
            <h3>${food.name}</h3>
            <p>₹${food.price}</p>
            <button onclick="orderFood('${food.name}')">
                Order Now
            </button>
        </div>
    `;
});

// ACCOUNT LOGIN

let accountName = "";
let characterGender = "girl";

const girlNames = [
    "sabarika","sara","priya","manisha",
    "ananya","divya","kavya","riya",
    "isha","meera","sneha","anu"
];

function login() {
    const name = document.getElementById("username").value.trim();
    const email = document.getElementById("email").value.trim();
    const password = document.getElementById("password").value;

    if (!name || !email || !password) {
        document.getElementById("loginMessage").innerText =
            "Please fill all the fields!";
        return;
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        document.getElementById("loginMessage").innerText =
            "Please enter a valid email!";
        return;
    }

    accountName = name;

    const isGirl = girlNames.includes(name.toLowerCase());

    // Girl account = Boy anime
    // Other account = Girl anime

    characterGender = isGirl ? "boy" : "girl";

    document.getElementById("character").innerText =
        characterGender === "boy" ? "🧑🏻‍🦱" : "👩🏻‍🦰";

    document.getElementById("loginMessage").innerText =
        "Welcome " + name + "! Your anime partner is ready ✨";

    document.getElementById("reaction").innerText =
        "Hello " + name + "! 👋";

    document.getElementById("deliveryStatus").innerText =
        "Your anime delivery partner is ready!";
}

// FOOD ORDER

function orderFood(foodName) {
    selectedFood = foodName;

    document.getElementById("reaction").innerText =
        "Preparing your " + foodName + "... 🍳";

    document.getElementById("deliveryStatus").innerText =
        "Your order is being prepared!";

    document.getElementById("deliveryStatus").scrollIntoView({
        behavior:"smooth",
        block:"center"
    });
}

// DELIVERY ANIMATION

function deliverFood() {

    if (!accountName) {
        document.getElementById("reaction").innerText =
            "Oops! Please sign in first! 😅";

        document.getElementById("deliveryStatus").innerText =
            "Create your account to meet your anime delivery partner.";

        return;
    }

    const character = document.getElementById("character");

    character.innerText =
        characterGender === "boy" ? "🧑🏻‍🦱" : "👩🏻‍🦰";

    character.animate([
        {transform:"translateX(0) rotate(0deg)"},
        {transform:"translateX(-35px) rotate(-15deg)"},
        {transform:"translateX(35px) rotate(15deg)"},
        {transform:"translateX(0) rotate(0deg)"}
    ],{
        duration:1200,
        iterations:1
    });

    document.getElementById("reaction").innerText =
        "Oops! Sorry for the late delivery! 😅";

    document.getElementById("deliveryStatus").innerText =
        "Your " + selectedFood + " is here! Enjoy your meal! ❤️";

    setTimeout(() => {
        document.getElementById("reaction").innerText =
            "Here you go! Your food is here! 🍱";

        character.animate([
            {transform:"translateY(0)"},
            {transform:"translateY(-40px)"},
            {transform:"translateY(0)"}
        ],{
            duration:900
        });

    },1800);
}

</script>

</body>
</html>
