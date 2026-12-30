# Raouff
A web application for capturing photos with user permission and consent.
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>التقاط صورة</title>
    <style>
        body {
            font-family: system-ui, -apple-system, sans-serif;
            background-color: #f4f4f9;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            max-width: 500px;
            width: 100%;
        }
        video, canvas {
            width: 100%;
            border-radius: 8px;
            background: #222;
            margin-top: 15px;
        }
        canvas {
            display: none;
        }
        button {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 8px;
            cursor: pointer;
            margin: 10px 5px;
            transition: background 0.2s;
        }
        button:hover {
            background-color: #0056b3;
        }
        button:disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }
        #downloadBtn {
            background-color: #28a745;
            display: none;
        }
        #downloadBtn:hover {
            background-color: #218838;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>التقاط صورة بالكاميرا</h2>
    <p>يرجى السماح للمتصفح بالوصول إلى الكاميرا عند ظهور الطلب.</p>

    <div>
        <button id="startBtn">تشغيل الكاميرا</button>
        <button id="captureBtn" disabled>التقاط صورة</button>
        <button id="downloadBtn">تحميل الصورة</button>
    </div>

    <video id="video" autoplay playsinline></video>
    <canvas id="canvas"></canvas>
</div>

<script>
    const startBtn = document.getElementById('startBtn');
    const captureBtn = document.getElementById('captureBtn');
    const downloadBtn = document.getElementById('downloadBtn');
    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    let stream = null;

    // 1. طلب إذن الكاميرا وتشغيلها
    startBtn.addEventListener('click', async () => {
        try {
            stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
            video.srcObject = stream;
            video.style.display = 'block';
            canvas.style.display = 'none';
            downloadBtn.style.display = 'none';
            captureBtn.disabled = false;
            startBtn.textContent = 'إعادة تشغيل الكاميرا';
        } catch (err) {
            alert('تعذر الوصول إلى الكاميرا. تأكد من منح الإذن في المتصفح.');
        }
    });

    // 2. التقاط الصورة من الفيديو
    captureBtn.addEventListener('click', () => {
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        const context = canvas.getContext('2d');
        context.drawImage(video, 0, 0, canvas.width, canvas.height);

        // إظهار الصورة الملتقطة وإخفاء الفيديو
        video.style.display = 'none';
        canvas.style.display = 'block';
        downloadBtn.style.display = 'inline-block';
    });

    // 3. تحميل الصورة على جهاز المستخدم
    downloadBtn.addEventListener('click', () => {
        const link = document.createElement('a');
        link.download = 'my-photo.png';
        link.href = canvas.toDataURL('image/png');
        link.click();
    });
</script>

</body>
</html>
