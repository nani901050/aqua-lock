# aqua-lock
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Quotation - Aqua Lock Waterproofing</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 40px;
      max-width: 800px;
    }

    .header {
      display: flex;
      justify-content: center;
      align-items: center;
    }

    h2 {
      color: red;
      margin-bottom: 0;
      text-align:center;
    }

    .subheader {
      color:white;
      font-weight: bold;
      background:#063970;
      padding: 1px;
      margin-top:0;
    }

    .section {
      margin-top: 20px;
    }

    label {
      font-weight: bold;
    }

    textarea, input {
      width: 100%;
      padding: 8px;
      margin: 6px 0;
      font-size: 14px;
    }

    .readonly {
      display: none;
      white-space: pre-wrap;
      font-size: 14px;
    }
    .hr{
      margin-top:0;
    }

    ol {
      padding-left: 20px;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      margin-right: 10px;
      cursor: pointer;
    }

    @media print {
      input, textarea, button {
        display: none;
      }

      .readonly {
        display: block;
      }

      /* --- THIS IS THE ADDED RULE --- */
      .subheader {
        -webkit-print-color-adjust: exact; /* For Chrome, Safari, etc. */
        color-adjust: exact; /* Standard property */
        background: #063970 !important;
        color: white !important;
      }
    }
  </style>
</head>
<body>

  <div class="header">
    <img src="" alt="Dr Fixit Logo" style="height: 80px; margin-right: 20px;">
    
    <div style="flex-grow: 1; text-align: center;">
      <h2>AQUA LOCK WATERPROOFING SERVICES</h2>
      <p class="subheader">CHEMICAL WATERPROOFING WORK RELATED REQUIREMENT</p>
      <p><strong>Naveen : CELL:</strong> 919347501969 MOTHINAGAR HYDERABAD</p>
    </div>
    
    <img src="fosroc.jpg" alt="Fosroc Logo" style="height: 80px; margin-left: 20px;">
  </div>
  <hr>
  <div class="section">
    <label>Write Quotation in the name:</label>
    <input type="text" id="quotationName" placeholder="Enter name" oninput="update('quotationName')">
    <p class="readonly" id="readonly_quotationName"></p>
  </div>

  <div class="section">
    <label>Quotation:</label>
    <textarea rows="10" id="quotationText" oninput="update('quotationText')">First Terraces work:
First cracks filling and patches and clearance at the area and filling the cracks chemical name sbr letexr fosroc powder mixing and crack filling. Terrace to coting Dr Fixit Roofseal classic.
Second Sidewall work:
First cracks filling and patches and clearance at the area and filling the cracks chemical name sbr letexr fosroc powder mixing and crack filling. Sidewall coating Smart Care Damp Proof Xtreme
Third Balcony & Bathroom Grouting:
Balcony & Bathroom tiles grouting and chemical filling, chemical name : myk laticrete epoxy grout and fosroc plugging
    </textarea>
    <button onclick="document.getElementById('quotationText').value=''; update('quotationText')">Clear</button>
    <p class="readonly" id="readonly_quotationText"></p>
  </div>

  <div class="section">
    <label>Total Area:</label>
    <textarea rows="3" id="totalArea" oninput="update('totalArea')">1200x35 = 42,000 sft
560x40 = 22,400 sft
Balcony & Bathroom Grouting
8000 + 3500 = 11,500</textarea>
    <p class="readonly" id="readonly_totalArea"></p>
  </div>

  <div class="section">
    <label>Used Material:</label>
    <ol>
      <li>POLYMER FOSROC</li>
      <li>RENDEROC PLUG FOSROC</li>
      <li>CRACKS POWDER DR.FIXIT</li>
      <li>FOSROC CHEMICAL</li>
      <li>DAM PROOF</li>
    </ol>
  </div>

  <div class="section">
    <label>Total Amount (Rs):</label>
    <input type="text" id="totalAmount" placeholder="Enter amount" oninput="update('totalAmount')">
    <p class="readonly" id="readonly_totalAmount"></p>
  </div>

  <div class="section">
    <p><strong>5 Years warranty</strong></p>
    <p><strong>Naveen:</strong> 919347501969</p>
  </div>

  <button onclick="window.print()">Print / Save as PDF</button>

  <script>
    function update(id) {
      const input = document.getElementById(id);
      const output = document.getElementById('readonly_' + id);
      output.textContent = input.value;
    }

    // Initialize readonly values
    ['quotationName', 'quotationText', 'totalArea', 'totalAmount'].forEach(update);
  </script>

</body>
</html>
