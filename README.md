# App
Embedded app
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Floating Overlay App</title>
    <style>
        * {
            margin:  0;
            padding: 0;
            box-sizing:  border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background:  linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .main-content {
            color: white;
            text-align: center;
            z-index: 1;
        }

        .main-content h1 {
            font-size: 2.5rem;
            margin-bottom:  1rem;
        }

        /* Floating Overlay Styles */
        .overlay {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background:  white;
            border-radius: 12px;
            box-shadow:  0 10px 40px rgba(0, 0, 0, 0.2);
            padding: 30px;
            max-width: 400px;
            width: 90%;
            z-index: 1000;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform:  translate(-50%, -60%);
            }
            to {
                opacity: 1;
                transform: translate(-50%, -50%);
            }
        }

        .overlay-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .overlay-header h2 {
            color: #333;
            font-size:  1.5rem;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #666;
            transition: color 0.2s;
        }

        . close-btn:hover {
            color: #333;
        }

        /* Image in overlay */
        .overlay-image {
            width: 100%;
            max-height: 200px;
            object-fit:  cover;
            border-radius:  8px;
            margin-bottom: 20px;
        }

        .overlay-content {
            text-align: left;
            margin-bottom: 20px;
        }

        .overlay-content p {
            color: #666;
            line-height: 1.6;
            margin-bottom: 10px;
        }

        . overlay-content h3 {
            color: #333;
            margin-bottom:  10px;
        }

        .overlay-actions {
            display: flex;
            gap: 10px;
        }

        .btn {
            flex: 1;
            padding:  12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.2s;
        }

        .btn-primary {
            background: #667eea;
            color: white;
        }

        .btn-primary:hover {
            background: #5568d3;
        }

        .btn-secondary {
            background: #f0f0f0;
            color: #333;
        }

        .btn-secondary:hover {
            background: #e0e0e0;
        }

        /* Backdrop overlay */
        .backdrop {
            position: fixed;
            top:  0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            z-index: 999;
            animation: fadeIn 0.3s ease-out;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        . backdrop. hidden {
            display: none;
        }

        . overlay. hidden {
            display: none;
        }
    </style>
</head>
<body>
    <!-- Main content -->
    <div class="main-content">
        <h1>My iOS-like App</h1>
        <p>Click the button below to see the floating overlay</p>
    </div>

    <!-- Backdrop -->
    <div class="backdrop" id="backdrop"></div>

    <!-- Floating Overlay -->
    <div class="overlay" id="overlay">
        <div class="overlay-header">
            <h2>Welcome! </h2>
            <button class="close-btn" onclick="closeOverlay()">✕</button>
        </div>

        <!-- Image -->
        <img src="https://via.placeholder.com/400x200? text=Your+Image+Here" alt="Overlay Image" class="overlay-image">

        <!-- Content -->
        <div class="overlay-content">
            <h3>Amazing Feature</h3>
            <p>This is your custom content!  You can add text, images, and more.</p>
            <p>The overlay appears in the middle of your screen with a nice animation.</p>
        </div>

        <!-- Action Buttons -->
        <div class="overlay-actions">
            <button class="btn btn-secondary" onclick="closeOverlay()">Dismiss</button>
            <button class="btn btn-primary" onclick="handleAction()">Learn More</button>
        </div>
    </div>

    <script>
        function closeOverlay() {
            const overlay = document.getElementById('overlay');
            const backdrop = document.getElementById('backdrop');
            overlay.classList.add('hidden');
            backdrop.classList.add('hidden');
        }

        function openOverlay() {
            const overlay = document.getElementById('overlay');
            const backdrop = document.getElementById('backdrop');
            overlay.classList. remove('hidden');
            backdrop. classList.remove('hidden');
        }

        function handleAction() {
            alert('Button clicked! Add your custom action here.');
        }

        // Open overlay on page load (optional)
        window.addEventListener('load', () => {
            openOverlay();
        });
    </script>
</body>
</html>