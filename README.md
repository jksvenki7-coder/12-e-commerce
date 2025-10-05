# 12-e-commerce<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group of Business - Multi Folder E-commerce</title>
<style>
  body { background: #181a20; color: #fff; font-family: Arial, sans-serif; margin: 0; padding: 0;}
  header { background: #16202a; text-align: center; font-size: 2em; font-weight: bold; color: #18f0f8; padding: 15px 0;}
  nav { display: flex; justify-content: center; background: #121618; padding: 10px 0 20px 0; gap: 18px; border-bottom: 1px solid #00f8ff33;}
  nav button { background: transparent; border: 2px solid #00ffff99; color: #fff; font-size: 1em; padding: 8px 24px; border-radius: 7px; cursor: pointer; font-weight: bold; transition: background .2s, color .2s;}
  nav button:hover, nav button.active { background: #0ff1c628; color: #00f8ff;}
  .main-center { text-align: center; margin-top: 32px;}
  .ecom-title { font-size: 1.3em; font-weight: bold; margin-bottom: 16px; color: #ffd700; text-shadow: 0 1px 10px #ffeea1;}
  .folder-bar { display: flex; justify-content: center; gap: 30px; margin-top: 12px; margin-bottom: 32px; flex-wrap: wrap;}
  .folder-btn { padding: 18px 32px; border: none; background: #11131d; color: #ffd700; font-size: 1.05em; border-radius: 14px; box-shadow: 0 0 16px #f7edb3f5; font-weight: bold; cursor: pointer; transition: transform .15s, background .15s; outline: 2px solid #fcc62e70; outline-offset: 2px;}
  .folder-btn:hover { background: #22262b; transform: scale(1.06); color: #fff261;}
  .back-btn { margin-top: 19px; padding: 10px 28px; font-size: 1em; border-radius: 7px; border: none; background: #ffd700; color: #0e0801; font-weight: bold; box-shadow: 0 0 14px #fdeaa5; cursor: pointer; letter-spacing: 2px;}
  .hidden { display: none;}
  .products-list { max-width: 460px; margin: 25px auto 11px auto; text-align: center;}
  .products-list .prod-item { margin: 11px 0; padding: 13px 10px; background: #252930; border-radius: 10px; font-size: 1.05em; color: #ffe28a; display: flex; align-items: center; justify-content: center; gap: 14px; box-shadow: 0 0 9px #2a3144;}
  .prod-item input[type='number']{ width: 61px; padding:4px; border-radius: 6px; border:1px solid #888; font-size: 1em; margin-left: 11px; margin-right:3px;}
  .prod-add-btn { margin-left: 10px; background: #ffe000 linear-gradient(#ffe000,#f9ad02); color: #222; border: none; font-weight: bold; border-radius: 6px; padding: 7px 16px; cursor: pointer; box-shadow: 0 1px 4px #b7b071;}
  .cart-box{ background: #252930; color: #ffd700; margin: 15px auto 13px auto; padding: 11px 20px 2px 20px; border-radius: 13px; box-shadow: 0 0 9px #ffe96163; max-width: 435px;}
  .cart-list { list-style: none; margin: 0; padding:0; font-size: .98em;}
  .cart-list li { border-bottom: 1px solid #33290a4f; margin: 6px 0; padding-bottom: 3px; }
  .submit-btn { margin: 13px 0 10px 0; padding: 10px 32px; font-size: 1em; border-radius: 7px; border: none; background: #ffd700; color: #161205; font-weight: bold; box-shadow: 0 0 12px #fce37d; cursor: pointer; letter-spacing: 2px;}
  .customer-details { background: #293141; margin: 15px auto 0 auto; padding: 11px 22px; color: #fff; border-radius: 10px; max-width:390px; text-align: left; font-size: 1em;}
  .customer-details label{ display:block; font-weight:bold; margin-top:10px; color:#ffd400;}
  .customer-details input, .customer-details textarea{ width:100%; margin:4px 0 0 0; border-radius:5px; padding:5px; font-size:.95em;}
</style>
</head>
<body>
<header>JKS Group of Business</header>
<nav>
  <button class="active" id="nav-dashboard">Dashboard</button>
  <button id="nav-profile">Profile</button>
  <button id="nav-wallet">Wallet</button>
  <button id="nav-orders">Orders</button>
  <button id="nav-camera">Camera</button>
  <button id="nav-maps">Google Maps</button>
</nav>
<main>
  <div id="main-page" class="main-center">
    <div class="ecom-title">My E-commerce</div>
    <div class="folder-bar">
      <button class="folder-btn" data-folder="E-commerce">E-commerce</button>
      <button class="folder-btn" data-folder="Food">Food</button>
      <button class="folder-btn" data-folder="Pharmacy">Pharmacy</button>
      <button class="folder-btn" data-folder="Others">Others</button>
    </div>
  </div>

  <!-- Products, Cart, Customer Details Section -->
  <div id="products-section" class="hidden">
    <div class="ecom-title" id="section-title"></div>
    <div class="products-list" id="products-list"></div>
    <div class="cart-box">
      <h3>Cart</h3>
      <ul class="cart-list" id="cart-list"></ul>
      <button class="submit-btn" id="submit-order" disabled>Submit Order via WhatsApp</button>
    </div>
    <form class="customer-details hidden" id="customer-details-form">
      <label>Name:</label>
      <input type="text" id="cust-name" required>
      <label>Mobile Number:</label>
      <input type="tel" id="cust-mobile" required pattern="^\+?\d{10,15}$" placeholder="+919876543210">
      <label>Delivery Address:</label>
      <textarea id="cust-address" required rows="2"></textarea>
      <button type="submit" class="submit-btn">Send Order</button>
    </form>
    <button class="back-btn" id="products-back-btn">Back</button>
  </div>

  <!-- Others section - Person details only -->
  <div id="others-section" class="hidden">
    <div class="ecom-title">Other Services (Custom Order)</div>
    <form class="customer-details" id="others-order-form">
      <label>Name:</label>
      <input type="text" id="others-name" required>
      <label>Mobile Number:</label>
      <input type="tel" id="others-mobile" required pattern="^\+?\d{10,15}$" placeholder="+919876543210">
      <label>Order Details:</label>
      <textarea id="others-order" required rows="3"></textarea>
      <label>Delivery Address:</label>
      <textarea id="others-address" required rows="2"></textarea>
      <button type="submit" class="submit-btn">Send Order via WhatsApp</button>
    </form>
    <button class="back-btn" id="others-back-btn">Back</button>
  </div>
</main>

<script>
const ecommerceData = {
  "E-commerce": {
    "categories": [
      "Groceries", "Milk", "Meat", "Fruits & Vegetables", "Flowers", "Snacks", "Drinks", "Others"
    ],
    "items": {
      "Groceries": ["Sona Masoori", "Basmati Rice", "Wheat Atta", "Maida", "Suji", "Toor Dal", "Moong Dal", "Channa Dal", "Masoor Dal", "Salt", "Sugar", "Tea Powder", "Coffee Powder"],
      "Milk": ["Milk", "Curd", "Butter", "Paneer", "Ghee", "Buttermilk"],
      "Meat": ["Chicken", "Mutton", "Fish", "Eggs", "Prawns", "Crabs"],
      "Fruits & Vegetables": ["Banana", "Apple", "Mango", "Grapes", "Orange", "Tomato", "Potato", "Onion", "Carrot", "Bitter Gourd"],
      "Flowers": ["Rose", "Jasmine", "Marigold", "Lotus", "Chrysanthemum"],
      "Snacks": ["Samosa", "Sev", "Bhujia", "Bonda", "Bajji", "Vada", "Pakoda", "Chips", "Mixture"],
      "Drinks": ["Thumsup", "Mirinda", "Sprite", "Red Bull", "Monster", "Jil Jeera", "Mango Juice", "Lassi"],
      "Others": []
    }
  },
  "Food": {
    "categories": [
      "Tiffens", "Biriyani", "Fried Rice", "Starters", "Ice Cream", "Juices & Shakes", "Snacks & Chats",
      "Rolls", "Kababs", "Fried Chicken", "Burgers", "Pizzas", "Desserts", "Others"
    ],
    "items": {
      "Tiffens": ["Idli", "Dosa", "Vada", "Pesarattu", "Upma", "Poori", "Pongal"],
      "Biriyani": ["Chicken Biryani", "Mutton Biryani", "Egg Biryani", "Veg Biryani", "Paneer Biryani"],
      "Fried Rice": ["Egg Fried Rice", "Chicken Fried Rice", "Veg Fried Rice", "Schezwan Fried Rice"],
      "Starters": ["Veg Spring Roll", "Paneer Tikka", "Chicken 65", "Gobi 65", "Mushroom 65"],
      "Ice Cream": ["Vanilla", "Chocolate", "Strawberry", "Kulfi", "Matka", "Cassata"],
      "Juices & Shakes": ["Orange Juice", "Sugarcane Juice", "Mango Shake", "Chocolate Shake", "Banana Shake"],
      "Snacks & Chats": {
        "categories": ["Snacks", "Chats"],
        "items": {
          "Snacks": ["Bonda", "Bajji", "Vada", "Mirchi Bajji", "Cut Bajji", "Onion Bajji", "Pakoda", "Mixture", "Chips"],
          "Chats": ["Masala Puri", "Pani Puri", "Gobi Chat", "Paneer Chat", "Pav Bhaji", "Mushroom Chat", "Egg Chat", "Cutlet Chat"]
        }
      },
      "Rolls": ["Chicken Roll", "Egg Roll", "Paneer Roll", "Veg Roll"],
      "Kababs": ["Chicken Kabab", "Mutton Kabab", "Veg Kabab"],
      "Fried Chicken": ["Chicken Wings", "Chicken Popcorn", "Chicken Drumstick"],
      "Burgers": ["Veg Burger", "Chicken Burger", "Cheese Burger"],
      "Pizzas": ["Margherita", "Farmhouse", "Pepperoni"],
      "Desserts": ["Gulab Jamun", "Rasgulla", "Kheer", "Fruit Salad"],
      "Others": []
    }
  },
  "Pharmacy": {
    "categories": ["Medicines", "Others"],
    "items": {
      "Medicines": ["Paracetamol", "Dolo 650", "Cough Syrup", "Cetirizine", "Vitamin C", "Bandage Roll", "Cotton Pack", "Pain Balm"],
      "Others": []
    }
  }
};

let cart = [];
let currentFolder = null;
let currentSubFolder = null;

// Navbar & section refs
const navHome = document.getElementById('nav-dashboard');
const navProfile = document.getElementById('nav-profile');
const navWallet = document.getElementById('nav-wallet');
const navOrders = document.getElementById('nav-orders');
const navCamera = document.getElementById('nav-camera');
const navMaps = document.getElementById('nav-maps');

const mainPage = document.getElementById('main-page');
const productsSection = document.getElementById('products-section');
const othersSection = document.getElementById('others-section');

const productsList = document.getElementById('products-list');
const cartList = document.getElementById('cart-list');
const submitBtn = document.getElementById('submit-order');
const customerForm = document.getElementById('customer-details-form');

const othersOrderForm = document.getElementById('others-order-form');

const productsBackBtn = document.getElementById('products-back-btn');
const othersBackBtn = document.getElementById('others-back-btn');

// Initialize
function init() {
  navHome.onclick = ()=>showMain();
  navProfile.onclick = ()=>alert('Profile section - Coming Soon');
  navWallet.onclick = ()=>alert('Wallet section - Coming Soon');
  navOrders.onclick = ()=>alert('Orders section - Coming Soon');
  navCamera.onclick = ()=>alert('Camera section - Coming Soon');
  navMaps.onclick = ()=>alert('Google Maps section - Coming Soon');

  document.querySelectorAll('.folder-btn').forEach(btn=>{
    btn.onclick = ()=>{openFolder(btn.dataset.folder);}
  });
  productsBackBtn.onclick = ()=>showMain();
  othersBackBtn.onclick = ()=>showMain();

  submitBtn.onclick =()=>showCustomerForm();
  customerForm.onsubmit = submitOrder;

  othersOrderForm.onsubmit = othersOrderSubmit;

  showMain();
}

function showMain(){
  mainPage.classList.remove('hidden');
  productsSection.classList.add('hidden');
  othersSection.classList.add('hidden');
  cart = [];
  refreshCart();
  currentFolder = null;
  currentSubFolder = null;
  submitBtn.disabled = true;
  customerForm.classList.add('hidden');
}

function openFolder(folder){
  if(folder === "Others"){
    mainPage.classList.add('hidden');
    productsSection.classList.add('hidden');
    othersSection.classList.remove('hidden');
    return;
  }
  mainPage.classList.add('hidden');
  productsSection.classList.remove('hidden');
  othersSection.classList.add('hidden');
  currentFolder = folder;
  currentSubFolder = null;
  showCategories(folder);
  cart = [];
  refreshCart();
  submitBtn.disabled = true;
  customerForm.classList.add('hidden');
}

function showCategories(folder){
  productsList.innerHTML = '';
  const folderData = ecommerceData[folder];
  if(!folderData) return;

  if(folderData.categories){
    folderData.categories.forEach(cat=>{
      const div = document.createElement('div');
      div.className = 'prod-item';
      div.textContent = cat;
      div.style.fontWeight = 'bold';
      div.style.cursor = 'pointer';
      div.onclick = ()=>openSubCategory(folder,cat);
      productsList.appendChild(div);
    });
  } else if(folderData.items){
    showItemsList(folderData.items, folder);
  }
}

function openSubCategory(folder,subcat){
  currentSubFolder = subcat;
  const catData = ecommerceData[folder];
  if(!catData) return;
  const subcatData = catData.items[subcat];
  if(!subcatData) return;

  if(subcatData.categories){
    productsList.innerHTML = '';
    subcatData.categories.forEach(cat=>{
      const div = document.createElement('div');
      div.className = 'prod-item';
      div.textContent = cat;
      div.style.fontWeight = 'bold';
      div.style.cursor = 'pointer';
      div.onclick = ()=>showItemsList(subcatData.items[cat], cat);
      productsList.appendChild(div);
    });
  } else if(subcatData.items){
    showItemsList(subcatData.items, subcat);
  } else if(Array.isArray(subcatData)){
    showItemsList(subcatData, subcat);
  }
}

function showItemsList(items, category){
  productsList.innerHTML = '';
  items.forEach(item=>{
    const div = document.createElement('div');
    div.className = 'prod-item';

    let unit = "Qty";
    if(currentFolder==="Groceries"){
      unit = item.toLowerCase().includes('kg') ? 'Kg' : 'Nos';
    } else if(currentFolder==="Milk"){
      unit = item.toLowerCase().includes('g') || item.toLowerCase().includes('ml') ? "Grams" : "Qty";  
    } else if(currentFolder==="Meat"){
      unit = item.toLowerCase().includes('egg') ? "Nos" : "Kg";  
    } else if(currentFolder==="Food"){
      unit = category && ["Starters","Rolls","Burgers","Fried Chicken","Pizzas"].includes(category) ? "Plates" : "Qty";  
    } else if(currentFolder==="Pharmacy"){
      unit = item.toLowerCase().includes('sheet') ? "Sheets" : "Bottles";
    }

    div.textContent = item + " ";

    const input = document.createElement('input');
    input.type = "number";
    input.min = '1';
    input.value = '1';
    input.style.width = "60px";
    input.style.marginLeft = "8px";

    const label = document.createElement('span');
    label.textContent = " " + unit;
    label.style.marginLeft = "6px";

    const addBtn = document.createElement('button');
    addBtn.textContent = "Add to Cart";
    addBtn.className = "prod-add-btn";
    addBtn.style.marginLeft = "10px";
    addBtn.onclick = () => addToCart(item, Number(input.value), unit);

    div.appendChild(input);
    div.appendChild(label);
    div.appendChild(addBtn);

    productsList.appendChild(div);
  });
}

function addToCart(name, qty, unit){
  if(qty < 1){
    alert("Quantity should be at least 1");
    return;
  }
  const idx = cart.findIndex(c => c.name === name && c.unit === unit);
  if(idx >= 0){
    cart[idx].qty += qty;
  } else {
    cart.push({name, qty, unit});
  }
  refreshCart();
}

function refreshCart(){
  const ul = cartList;
  ul.innerHTML = '';
  cart.forEach(c=>{
    const li = document.createElement('li');
    li.textContent = `${c.name} - ${c.qty} ${c.unit}`;
    ul.appendChild(li);
  });
  submitBtn.disabled = cart.length === 0;
  if(cart.length > 0){
    customerForm.classList.remove('hidden');
  } else {
    customerForm.classList.add('hidden');
  }
}

function showCustomerForm(){
  document.getElementById('customer-details-form').scrollIntoView({behavior:"smooth"});
}

function submitOrder(e){
  e.preventDefault();
  if(cart.length === 0){
    alert("Cart is empty!");
    return;
  }
  const name = document.getElementById('cust-name').value.trim();
  const mobile = document.getElementById('cust-mobile').value.trim();
  const address = document.getElementById('cust-address').value.trim();

  if(!name || !mobile || !address){
    alert("Please fill all details");
    return;
  }

  let orderText = `Order from ${name}\nMobile: ${mobile}\nAddress: ${address}\n\nItems:\n`;
  cart.forEach(item=>{
    orderText += `- ${item.name} : ${item.qty} ${item.unit}\n`;
  });

  // WhatsApp Number with country code
  const whatsappNumber = '919877143043';
  const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(orderText)}`;
  window.open(whatsappUrl, '_blank');

  alert("Order sent via WhatsApp successfully!");
  showMain();
}

// Others section form submit
document.getElementById('others-order-form').onsubmit = (e)=>{
  e.preventDefault();
  const name = document.getElementById('others-name').value.trim();
  const mobile = document.getElementById('others-mobile').value.trim();
  const orderDet = document.getElementById('others-order').value.trim();
  const addr = document.getElementById('others-address').value.trim();

  if(!name || !mobile || !orderDet || !addr){
    alert("Please fill all fields");
    return;
  }

  let orderText = `Order from ${name}\nMobile: ${mobile}\nAddress: ${addr}\nOrder Details:\n${orderDet}`;

  const whatsappNumber = '919877143043';
  const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(orderText)}`;
  window.open(whatsappUrl, '_blank');

  alert("Order sent via WhatsApp successfully!");
  document.getElementById('others-order-form').reset();
  showMain();
}

init();
</script>

</body>
</html>
