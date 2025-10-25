The HTML Part

<meta charset="UTF-8">

understand all types of letters and symbols, even emojis! 


<script src="https://cdnjs.cloudflare.com/...jspdf.umd.min.js">

get a special tool from the internet that helps turn our invoice into a PDF file like a picture you cant change


The CSS Part (The Pretty Decorations)

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

Take every element on the page (* means everything) and remove all extra space around them. Make them fit perfectly in their boxes.


body {
    background: linear-gradient(135deg, #f5f7fa 0%, #e4e8eb 100%);
}

Make the background look like a smooth color change from light blue to grey, like a sunset gradient! The numbers tell it which direction and colors.


.container {
    max-width: 900px;
    border-radius: 12px;
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
}

Make the main box no wider than 900 tiny units, give it rounded corners (12 units round), and add a soft shadow behind it so it looks like its floating!


input:hover {
    border-color: #bdc3c7;
}

When your mouse arrow touches an input box (hover = touching), change the border color to make it look special!


input:focus {
    border-color: #3498db;
    box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
}

When you click inside a box to type (focus = clicked and ready to type), make the border blue and add a glowing blue shadow around it!
yp7

The JavaScript Part


let items = [];

Create an empty shopping cart called 'items' where well store all the things the customer bought. [] means its empty right now.


document.addEventListener('DOMContentLoaded', () => {

 Wait for the entire page to finish loading (like waiting for all your toys to be unpacked), then do something.


function generateInvoiceNumber() {
    return 'INV-' + Math.floor(Math.random() * 10000).toString().padStart(4, '0');
}
 
 Make a random invoice number! 
- `Math.random()` = Pick a random decimal between 0 and 1 (like 0.7483)
- `* 10000` = Multiply by 10000 (now its 7483.something)
- `Math.floor()` = Remove the decimal part (now just 7483)
- `.toString()` = Turn it into text
- `.padStart(4, '0')` = If its less than 4 digits, add zeros in front (7483 stays 7483, but 42 becomes 0042)
- `'INV-' +` = Add 'INV-' in front, so final result: INV-7483


function addItem() {
    const name = document.getElementById('itemName').value;

Create a variable called 'name' and fill it with whatever text is typed in the box with id 'itemName'. Its like reading what someone wrote on a piece of paper.


if (!name || isNaN(qty) || isNaN(price)) {
    alert('Please fill in all fields correctly');
    return;
}

Check if something is wrong:
- `!name` = name is empty
- `isNaN(qty)` = quantity is Not a Number (isNaN = is Not a Number?)
- If ANY of these are true, show a popup warning and stop (return = stop and exit)"


items.push({ name, qty, price });

Add a new item to our shopping cart! The `{}` creates a package containing the name, quantity, and price all together. `push()` means 'add to the end of the list'.


items.forEach((item) => {

Go through each item in our shopping cart one by one. For each item, do the code inside. Its like going through your toy box and doing something with each toy.


const card = document.createElement('div');
card.className = 'item-card';

Make a new box (div) from scratch! Then give it a name tag 'item-card' so we can decorate it with our CSS styles.


card.innerHTML = `...`;

Fill the inside of this box with HTML code. The backticks `` let us write multiple lines and use ${} to insert variables (like mad libs!)


const subtotal = items.reduce((sum, item) => sum + (item.qty * item.price), 0);

Add up all the prices! 
- `reduce()` = Go through the list and combine everything into one number
- `(sum, item)` = 'sum' is our running total, 'item' is the current item we're looking at
- `sum + (item.qty * item.price)` = Add (quantity × price) to our total
- `0` = Start counting from 0


function formatToINR(number) {
    return new Intl.NumberFormat('en-IN', {
        style: 'currency',
        currency: 'INR',
        minimumFractionDigits: 2
    }).format(number);
}

Turn a boring number like 1500 into a pretty money format like ₹1,500.00:
- `Intl.NumberFormat` = International number formatter (fancy tool!)
- `'en-IN'` = Use Indian English style
- `currency: 'INR'` = Show Indian Rupees (₹)
- `minimumFractionDigits: 2` = Always show 2 decimal places (.00)


### **The PDF Generation Part**


const doc = new jsPDF();

Create a new blank PDF document using our special jsPDF tool we downloaded earlier!


doc.setFontSize(24);
doc.text('INVOICE', 105, 20, { align: 'center' });

Make the text size 24 (bigger = larger text), then write 'INVOICE' at position (105, 20) on the page. The page is like graph paper with x and y coordinates. `align: 'center'` means center it!


doc.autoTable({
    startY: tableStartY,
    head: [['Item Description', 'Quantity', 'Rate', 'Amount']],
    body: tableData,

Make a fancy table automatically!
- `startY` = Where to start drawing from the top
- `head` = The header row (the labels on top)
- `body` = All the data rows (the actual information)
- The `[[]]` means rows and columns like a spreadsheet"


doc.save(`invoice-${invoiceNumber}.pdf`);

Save the PDF file! The name will be 'invoice-' plus the invoice number plus '.pdf'. The `${}` lets us insert the invoice number into the filename!


1. **HTML** = The skeleton (what things are)
2. **CSS** = The clothes and decorations (how things look)
3. **JavaScript** = The brain (what things do)

This code lets you:
- Type in customer info 📝
- Add items they bought 🛒
- Calculate the total automatically 🧮
- Print a fancy PDF receipt 🖨️

