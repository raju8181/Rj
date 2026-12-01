# Rj
JSl batch sticker scanner 

<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Live Camera Batch Scanner</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.css">
  <style>
    body { font-family: sans-serif; text-align: center; padding: 20px; background: #f4f4f9; }
    #image-container { max-width: 100%; max-height: 400px; margin: 10px auto; display: none; }
    img { max-width: 100%; display: block; }
    .btn { padding: 12px 20px; font-size: 16px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; margin: 5px; }
    input[type="text"] { padding: 10px; font-size: 16px; width: 80%; max-width: 300px; margin: 10px 0; font-family: monospace; }
    #qrcode { margin-top: 20px; display: flex; justify-content: center; }
  </style>
</head>
<body>
  <h2>Live Batch Sticker Scanner</h2>
  <div>
    <button class="btn" onclick="document.getElementById('cameraInput').click()">Take Photo</button>
    <input type="file" id="cameraInput" accept="image/*" capture="environment" style="display: none;">
  </div>
  
  <div id="image-container">
    <img id="image" src="" alt="Source">
  </div>
  <br>
  <button class="btn" id="cropBtn" style="display: none;">Crop & Scan</button>
  
  <div>
    <input type="text" id="batchCode" placeholder="Extracted Batch Code" readonly>
    <br>
    <button class="btn" onclick="copyCode()">Copy Code</button>
  </div>

  <div id="qrcode"></div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.js"></script>
  <script>
    let cropper;
    const cameraInput = document.getElementById('cameraInput');
    const image = document.getElementById('image');
    const container = document.getElementById('image-container');
    const cropBtn = document.getElementById('cropBtn');
    const batchInput = document.getElementById('batchCode');
    const qrContainer = document.getElementById('qrcode');

    cameraInput.addEventListener('change', (e) => {
      const files = e.target.files;
      if (files && files.length > 0) {
        const reader = new FileReader();
        reader.onload = (event) => {
          image.src = event.target.result;
          container.style.display = 'block';
          if (cropper) cropper.destroy();
          cropper = new Cropper(image, { aspectRatio: NaN, viewMode: 1 });
          cropBtn.style.display = 'inline-block';
        };
        reader.readAsDataURL(files[0]);
      }
    });

    cropBtn.addEventListener('click', () => {
      if (!cropper) return;
      const canvas = cropper.getCroppedCanvas();
      canvas.toBlob(async (blob) => {
        try {
          batchInput.value = "Reading...";
          const { data: { text } } = await Tesseract.recognize(blob, 'eng');
          const extracted = extractBatch(text);
          batchInput.value = extracted;
          generateQR(extracted);
        } catch (err) {
          batchInput.value = "Error reading text";
        }
      });
    });

    function extractBatch(text) {
      const match = text.match(/batch\s*(?:no|number)?[\s.:#-]*([A-Z0-9-]{6,15})/i);
      return match ? match[1].toUpperCase() : text.replace(/\s+/g, ' ').trim();
    }

    function generateQR(text) {
      qrContainer.innerHTML = '';
      if (!text) return;
      new QRCode(qrContainer, { text: text, width: 200, height: 200 });
    }

    function copyCode() {
      if (!batchInput.value || batchInput.value.includes("...")) return;
      navigator.clipboard.writeText(batchInput.value).then(() => {
        alert("Code copied to clipboard: " + batchInput.value);
      }).catch(err => {
        alert("Failed to copy text.");
      });
    }
  </script>
</body>
</html>

