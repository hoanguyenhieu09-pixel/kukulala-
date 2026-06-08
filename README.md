<!DOCTYPE html>
<html lang="en" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Image Classifier Dashboard - Teachable Machine</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#f5f3ff',
                            100: '#ede9fe',
                            500: '#8b5cf6',
                            600: '#7c3aed',
                            700: '#6d28d9',
                            900: '#4c1d95',
                        }
                    }
                }
            }
        }
    </script>

    <!-- TensorFlow.js and Teachable Machine Libraries -->
    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.22.0/dist/tf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8.5/dist/teachablemachine-image.min.js"></script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        /* Smooth state transitions */
        .fade-enter {
            opacity: 0;
            transform: scale(0.95);
        }
        .fade-enter-active {
            opacity: 1;
            transform: scale(1);
            transition: opacity 300ms ease-out, transform 300ms ease-out;
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex flex-col justify-between overflow-x-hidden">

    <!-- Top Navigation Bar -->
    <header class="border-b border-slate-800 bg-slate-900/50 backdrop-blur-md sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="bg-brand-600 p-2 rounded-xl text-white shadow-lg shadow-brand-500/30">
                    <i data-lucide="cpu" class="w-6 h-6"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight bg-gradient-to-r from-white to-slate-400 bg-clip-text text-transparent">
                        VisionAI
                    </h1>
                    <p class="text-xs text-slate-400">On-Device Image Classification</p>
                </div>
            </div>
            
            <!-- Connection/State Badge -->
            <div class="flex items-center space-x-2">
                <span id="status-dot" class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse"></span>
                <span id="status-text" class="text-xs font-semibold text-slate-300 uppercase tracking-wider">Loading Model...</span>
            </div>
        </div>
    </header>

    <!-- Main Content Grid -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col gap-8">
        
        <!-- Status & Error Notifications -->
        <div id="notification-banner" class="hidden transform transition-all duration-300">
            <!-- Filled dynamically -->
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- Left Panel: Configuration & Image Input -->
            <div class="lg:col-span-7 flex flex-col gap-6">
                
                <!-- Model Configuration Card -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-6 shadow-xl">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-2.5">
                            <i data-lucide="settings" class="text-brand-500 w-5 h-5"></i>
                            <h2 class="text-md font-semibold text-white">Classifier Model Settings</h2>
                        </div>
                        <span class="text-xs bg-slate-800 px-2 py-1 rounded text-slate-400 font-mono">TensorFlow.js Ready</span>
                    </div>

                    <p class="text-xs text-slate-400 mb-4 leading-relaxed">
                        To test your custom training, paste your public Google Teachable Machine Share Link below. The application will automatically download your neural network configuration and run inferences directly inside your browser.
                    </p>

                    <div class="flex flex-col sm:flex-row gap-3">
                        <div class="relative flex-grow">
                            <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-slate-500">
                                <i data-lucide="link-2" class="w-4 h-4"></i>
                            </div>
                            <!-- Input cleared so you can add your own English model -->
                            <input type="text" id="model-url-input" 
                                   value="" 
                                   class="block w-full pl-10 pr-3 py-2.5 bg-slate-950 border border-slate-800 rounded-xl text-sm text-slate-200 placeholder-slate-600 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-transparent transition-all"
                                   placeholder="https://teachablemachine.withgoogle.com/models/YOUR_MODEL_ID/">
                        </div>
                        <button id="load-model-btn" class="px-5 py-2.5 bg-brand-600 hover:bg-brand-700 active:bg-brand-800 text-white font-medium text-sm rounded-xl shadow-lg shadow-brand-600/20 transition-all flex items-center justify-center gap-2">
                            <i data-lucide="refresh-cw" id="btn-spin" class="w-4 h-4"></i>
                            <span>Load Model</span>
                        </button>
                    </div>
                </div>

                <!-- Drag & Drop Classifier Workspace -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-6 shadow-xl flex-grow flex flex-col justify-between min-h-[400px]">
                    
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-2.5">
                            <i data-lucide="image" class="text-brand-500 w-5 h-5"></i>
                            <h2 class="text-md font-semibold text-white">Inference Canvas</h2>
                        </div>
                        <span class="text-xs text-slate-500">Auto-prediction enabled</span>
                    </div>

                    <!-- Drop Zone container -->
                    <div id="drop-zone" class="border-2 border-dashed border-slate-800 hover:border-brand-500/50 bg-slate-950/50 rounded-xl flex-grow flex flex-col items-center justify-center p-6 text-center cursor-pointer transition-all relative overflow-hidden group">
                        
                        <input type="file" id="image-loader" accept="image/*" class="hidden">
                        
                        <!-- Initial Drag & Drop Prompt -->
                        <div id="upload-prompt" class="space-y-4 pointer-events-none transition-all duration-300">
                            <div class="mx-auto w-16 h-16 rounded-full bg-slate-900 flex items-center justify-center border border-slate-800 group-hover:scale-110 transition-transform duration-300">
                                <i data-lucide="upload-cloud" class="w-8 h-8 text-slate-400 group-hover:text-brand-500 transition-colors"></i>
                            </div>
                            <div>
                                <p class="text-sm font-semibold text-slate-200">Drag & drop your test image here</p>
                                <p class="text-xs text-slate-500 mt-1">or <span class="text-brand-400 group-hover:underline">browse your local device</span></p>
                            </div>
                            <p class="text-[10px] text-slate-600 tracking-wider uppercase font-mono">Supports PNG, JPG, JPEG, WEBP</p>
                        </div>

                        <!-- Image Preview Render Container -->
                        <div id="preview-container" class="hidden w-full h-full flex items-center justify-center relative">
                            <img id="image-preview" class="max-h-[300px] w-auto max-w-full rounded-lg shadow-2xl object-contain border border-slate-800/80" alt="Preview element">
                            
                            <!-- Overlaid Hover Trigger to Swap Image -->
                            <div class="absolute inset-0 bg-slate-950/80 opacity-0 hover:opacity-100 flex flex-col items-center justify-center gap-2 rounded-lg transition-all duration-300">
                                <i data-lucide="refresh-cw" class="w-8 h-8 text-brand-400 animate-spin-slow"></i>
                                <p class="text-xs font-semibold text-white">Click or Drop to Change Image</p>
                            </div>
                        </div>

                    </div>

                    <div class="mt-4 flex items-center justify-between text-xs text-slate-500">
                        <span class="flex items-center gap-1">
                            <i data-lucide="shield-check" class="w-3.5 h-3.5 text-emerald-500"></i> Local processing
                        </span>
                        <span>Max upload size: 10MB</span>
                    </div>

                </div>

            </div>

            <!-- Right Panel: Analytical Results & Status Panel -->
            <div class="lg:col-span-5 flex flex-col gap-6">
                
                <!-- Prediction Output Analysis -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-6 shadow-xl flex-grow flex flex-col">
                    <div class="flex items-center justify-between mb-6">
                        <div class="flex items-center space-x-2.5">
                            <i data-lucide="bar-chart-3" class="text-brand-500 w-5 h-5"></i>
                            <h2 class="text-md font-semibold text-white">Classification Results</h2>
                        </div>
                        <span class="text-xs bg-brand-500/10 text-brand-400 px-2 py-0.5 rounded-full font-semibold border border-brand-500/20">Top Predictions</span>
                    </div>

                    <!-- Output States -->
                    <div id="prediction-states-container" class="flex-grow flex flex-col justify-center">
                        
                        <!-- STATE 1: Model Loading Splash / Spinner -->
                        <div id="results-state-loading" class="flex flex-col items-center justify-center py-12 text-center">
                            <div class="relative w-16 h-16 mb-4">
                                <div class="absolute inset-0 rounded-full border-4 border-slate-800"></div>
                                <div class="absolute inset-0 rounded-full border-4 border-t-brand-500 animate-spin"></div>
                            </div>
                            <h3 class="text-sm font-semibold text-slate-200">Initializing Classifier Neural Network</h3>
                            <p class="text-xs text-slate-500 mt-1 max-w-[250px] mx-auto">This takes a brief moment to secure nodes, shapes, and weights.</p>
                        </div>

                        <!-- STATE 2: Waiting for Image Input -->
                        <div id="results-state-empty" class="hidden flex flex-col items-center justify-center py-12 text-center">
                            <div class="w-16 h-16 rounded-full bg-slate-950 flex items-center justify-center border border-slate-800 mb-4 text-slate-500">
                                <i data-lucide="sparkles" class="w-8 h-8"></i>
                            </div>
                            <h3 class="text-sm font-semibold text-slate-200">Awaiting Target Image</h3>
                            <p class="text-xs text-slate-500 mt-1 max-w-[280px] mx-auto">Upload an image on the left side to trigger automated real-time local inference.</p>
                        </div>

                        <!-- STATE 3: Active Inference Results List -->
                        <div id="results-state-active" class="hidden space-y-6">
                            
                            <!-- Highlighted Top Prediction -->
                            <div class="p-4 bg-gradient-to-r from-brand-900/30 to-slate-950/50 rounded-xl border border-brand-500/30 shadow-lg shadow-brand-500/5">
                                <span class="text-[10px] font-bold tracking-wider text-brand-400 uppercase">Top Match</span>
                                <div class="flex items-center justify-between mt-1">
                                    <h3 id="top-class-name" class="text-2xl font-extrabold text-white tracking-tight truncate max-w-[70%]">--</h3>
                                    <span id="top-class-percentage" class="text-2xl font-extrabold text-brand-400 font-mono">0.0%</span>
                                </div>
                                <div class="w-full bg-slate-950 h-2.5 rounded-full mt-3 overflow-hidden border border-slate-800">
                                    <div id="top-class-progressbar" class="bg-gradient-to-r from-brand-600 to-brand-400 h-full rounded-full transition-all duration-500 ease-out" style="width: 0%"></div>
                                </div>
                            </div>

                            <!-- Remaining Categorical Confidence List (Sorted, max Top-5) -->
                            <div class="space-y-4">
                                <h4 class="text-xs font-bold text-slate-400 uppercase tracking-widest border-b border-slate-800 pb-2">Full Confidence Profile</h4>
                                <div id="prediction-list" class="space-y-3.5">
                                    <!-- Populated dynamically via JS -->
                                </div>
                            </div>

                        </div>

                    </div>
                </div>

                <!-- Quick Help / Information Panel -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-5 shadow-xl">
                    <h3 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-3 flex items-center gap-1.5">
                        <i data-lucide="help-circle" class="w-4 h-4 text-brand-500"></i> How to use your own Model?
                    </h3>
                    <ol class="text-xs text-slate-400 space-y-2 list-decimal list-inside leading-relaxed">
                        <li>Visit <a href="https://teachablemachine.withgoogle.com/" target="_blank" class="text-brand-400 hover:underline inline-flex items-center gap-0.5">Teachable Machine <i data-lucide="external-link" class="w-3 h-3"></i></a> and train a custom Image Model.</li>
                        <li>Click <strong class="text-slate-200">Export Model</strong> in your training dashboard.</li>
                        <li>Choose the <strong class="text-slate-200">Tensorflow.js</strong> tab, then select <strong class="text-slate-200">Upload (shareable link)</strong>.</li>
                        <li>Copy your generated share link, paste it in Settings above, and click "Load Model"!</li>
                    </ol>
                </div>

            </div>

        </div>
    </main>

    <!-- Page Footer -->
    <footer class="border-t border-slate-900 bg-slate-950/80 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-4">
            <p class="text-xs text-slate-500">
                &copy; 2026 VisionAI. Running fully in-browser powered by TensorFlow.js. No images are sent to any server.
            </p>
            <div class="flex items-center space-x-4">
                <a href="https://github.com/googlecreativelab/teachablemachine-community" target="_blank" class="text-xs text-slate-400 hover:text-brand-400 transition-colors flex items-center gap-1">
                    <i data-lucide="github" class="w-4 h-4"></i> GitHub Community
                </a>
            </div>
        </div>
    </footer>

    <!-- Script Block containing logical application controller -->
    <script>
        // Global State & UI Bindings
        let model = null;
        let activeModelUrl = "";
        let isModelLoading = false;

        const el = {
            statusDot: document.getElementById("status-dot"),
            statusText: document.getElementById("status-text"),
            modelUrlInput: document.getElementById("model-url-input"),
            loadModelBtn: document.getElementById("load-model-btn"),
            btnSpin: document.getElementById("btn-spin"),
            notificationBanner: document.getElementById("notification-banner"),
            
            // Upload & Input
            dropZone: document.getElementById("drop-zone"),
            imageLoader: document.getElementById("image-loader"),
            uploadPrompt: document.getElementById("upload-prompt"),
            previewContainer: document.getElementById("preview-container"),
            imagePreview: document.getElementById("image-preview"),

            // Result State Elements
            resultsLoading: document.getElementById("results-state-loading"),
            resultsEmpty: document.getElementById("results-state-empty"),
            resultsActive: document.getElementById("results-state-active"),

            // Prediction Displays
            topClassName: document.getElementById("top-class-name"),
            topClassPercentage: document.getElementById("top-class-percentage"),
            topClassProgressBar: document.getElementById("top-class-progressbar"),
            predictionList: document.getElementById("prediction-list")
        };

        // Initialize Lucide Icons
        function refreshIcons() {
            if (window.lucide) {
                window.lucide.createIcons();
            }
        }

        // Show a temporary banner notification (warning or custom instruction)
        function showNotification(type, message) {
            el.notificationBanner.innerHTML = `
                <div class="flex items-start gap-3 p-4 rounded-xl border ${
                    type === 'error' 
                        ? 'bg-rose-950/40 border-rose-800/50 text-rose-200' 
                        : 'bg-emerald-950/40 border-emerald-800/50 text-emerald-200'
                }">
                    <i data-lucide="${type === 'error' ? 'alert-triangle' : 'info'}" class="w-5 h-5 flex-shrink-0 mt-0.5"></i>
                    <div class="flex-grow">
                        <h4 class="text-sm font-bold">${type === 'error' ? 'Model Loading Error' : 'System Notice'}</h4>
                        <p class="text-xs opacity-90 mt-1">${message}</p>
                    </div>
                </div>
            `;
            el.notificationBanner.classList.remove("hidden");
            refreshIcons();
        }

        function clearNotification() {
            el.notificationBanner.classList.add("hidden");
        }

        // Setup Application States
        function setAppStatus(state, message) {
            clearNotification();
            
            if (state === "loading") {
                el.statusDot.className = "w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse";
                el.statusText.innerText = message || "Loading Model...";
                el.loadModelBtn.disabled = true;
                el.btnSpin.classList.add("animate-spin");
                
                // Show loader in prediction box
                el.resultsLoading.classList.remove("hidden");
                el.resultsEmpty.classList.add("hidden");
                el.resultsActive.classList.add("hidden");
            } else if (state === "ready") {
                el.statusDot.className = "w-2.5 h-2.5 rounded-full bg-emerald-500 animate-none shadow-lg shadow-emerald-500/50";
                el.statusText.innerText = "Model Active";
                el.loadModelBtn.disabled = false;
                el.btnSpin.classList.remove("animate-spin");

                // Toggle visibility states
                el.resultsLoading.classList.add("hidden");
                if (el.imagePreview.src && el.imagePreview.src !== "" && !el.previewContainer.classList.contains("hidden")) {
                    el.resultsEmpty.classList.add("hidden");
                    el.resultsActive.classList.remove("hidden");
                } else {
                    el.resultsEmpty.classList.remove("hidden");
                    el.resultsActive.classList.add("hidden");
                }
            } else if (state === "error") {
                el.statusDot.className = "w-2.5 h-2.5 rounded-full bg-rose-500 animate-none shadow-lg shadow-rose-500/50";
                el.statusText.innerText = "Connection Failed";
                el.loadModelBtn.disabled = false;
                el.btnSpin.classList.remove("animate-spin");

                el.resultsLoading.classList.add("hidden");
                el.resultsEmpty.classList.remove("hidden");
                el.resultsActive.classList.add("hidden");
                showNotification("error", message);
            }
        }

        // Asynchronously Fetch & Load Teachable Machine Network Layers
        async function loadTeachableMachineModel(urlInput) {
            if (isModelLoading) return;
            isModelLoading = true;
            
            // Format URL clean up
            let baseUrl = urlInput.trim();
            if (!baseUrl.endsWith('/')) {
                baseUrl += '/';
            }

            setAppStatus("loading", "Connecting Model...");

            try {
                const modelURL = baseUrl + "model.json";
                const metadataURL = baseUrl + "metadata.json";

                // TM library loads the model files on-the-fly directly inside browser
                model = await tmImage.load(modelURL, metadataURL);
                activeModelUrl = baseUrl;
                
                setAppStatus("ready");
                
                // If there's already an uploaded file waiting, run prediction instantly on the newly loaded model
                if (el.imagePreview.src && el.imagePreview.src !== "") {
                    triggerPrediction();
                }
            } catch (error) {
                console.error("TensorFlow Model Load Failure: ", error);
                setAppStatus(
                    "error", 
                    "Could not load the specified neural network. Ensure your URL matches a public Google Teachable Machine project link, your connection is active, and CORS is allowed by the model provider."
                );
            } finally {
                isModelLoading = false;
            }
        }

        // Trigger ML inference on user input target
        async function triggerPrediction() {
            if (!model) {
                setAppStatus("error", "No active model file present. Please check model settings configuration.");
                return;
            }

            if (!el.imagePreview.src || el.imagePreview.src === "" || el.previewContainer.classList.contains("hidden")) {
                return; // Nothing to predict
            }

            try {
                // Execute model class detection natively in browser memory
                const predictionArray = await model.predict(el.imagePreview);
                
                // Process, organize, and show top predictions
                renderPredictions(predictionArray);
            } catch (err) {
                console.error("Prediction engine failure: ", err);
                showNotification("error", "Failed to compile inference matrices. Try re-uploading a clean formatted image.");
            }
        }

        // Format and render results dynamically
        function renderPredictions(predictions) {
            // Sort predictions by probability confidence (highest index first)
            const sorted = [...predictions].sort((a, b) => b.probability - a.probability);

            // Fetch Top-1 class
            const topPrediction = sorted[0];
            const topPercentageVal = (topPrediction.probability * 100).toFixed(1);

            // Highlight top prediction elements with animations
            el.topClassName.innerText = topPrediction.className;
            el.topClassPercentage.innerText = topPercentageVal + "%";
            el.topClassProgressBar.style.width = topPercentageVal + "%";

            // Clean the categorical list panel and fill for up to Top-5 predictions
            el.predictionList.innerHTML = "";
            
            // Slice top-5 from the sorted list, omitting the primary element if there is only 1 class
            const subPredictions = sorted.slice(1, 5);

            if (subPredictions.length === 0) {
                el.predictionList.innerHTML = `
                    <div class="text-center py-4 text-xs text-slate-500">
                        No secondary classes defined in this model.
                    </div>
                `;
            } else {
                subPredictions.forEach((prediction) => {
                    const pctVal = (prediction.probability * 100).toFixed(1);
                    const item = document.createElement("div");
                    item.className = "space-y-1.5 transform transition-all duration-300";
                    
                    item.innerHTML = `
                        <div class="flex justify-between items-center text-xs">
                            <span class="font-medium text-slate-300 truncate max-w-[70%]">${prediction.className}</span>
                            <span class="font-mono text-slate-400">${pctVal}%</span>
                        </div>
                        <div class="w-full bg-slate-950/80 h-1.5 rounded-full overflow-hidden border border-slate-800/40">
                            <div class="bg-slate-700 h-full rounded-full transition-all duration-500 ease-out" style="width: ${pctVal}%"></div>
                        </div>
                    `;
                    el.predictionList.appendChild(item);
                });
            }

            // Ensure view state displays outputs cleanly
            el.resultsEmpty.classList.add("hidden");
            el.resultsActive.classList.remove("hidden");
        }

        // Handle Image loading from files/objects
        function processImageFile(file) {
            if (!file || !file.type.startsWith("image/")) {
                showNotification("error", "The uploaded file is not recognized as a valid image format.");
                return;
            }

            const reader = new FileReader();
            reader.onload = function(event) {
                el.imagePreview.src = event.target.result;
                
                // Show preview container & hide default upload instructions
                el.uploadPrompt.classList.add("hidden");
                el.previewContainer.classList.remove("hidden");

                // Execute automated prediction on file upload
                if (model) {
                    triggerPrediction();
                } else {
                    el.resultsEmpty.classList.remove("hidden");
                    el.resultsActive.classList.add("hidden");
                }
            };
            reader.readAsDataURL(file);
        }

        // Register DOM and Interactive UI Handlers
        function setupInteractionHandlers() {
            
            // Handle trigger button for file uploads
            el.dropZone.addEventListener("click", () => {
                el.imageLoader.click();
            });

            // Bind change on system file explorer trigger
            el.imageLoader.addEventListener("change", (e) => {
                if (e.target.files.length > 0) {
                    processImageFile(e.target.files[0]);
                }
            });

            // Drag and Drop Interactive Handlers
            ["dragenter", "dragover"].forEach(eventName => {
                el.dropZone.addEventListener(eventName, (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                    el.dropZone.classList.add("border-brand-500", "bg-slate-900/60");
                }, false);
            });

            ["dragleave", "drop"].forEach(eventName => {
                el.dropZone.addEventListener(eventName, (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                    el.dropZone.classList.remove("border-brand-500", "bg-slate-900/60");
                }, false);
            });

            el.dropZone.addEventListener("drop", (e) => {
                const dt = e.dataTransfer;
                const files = dt.files;
                if (files.length > 0) {
                    processImageFile(files[0]);
                }
            });

            // Model Loading Configuration Trigger
            el.loadModelBtn.addEventListener("click", () => {
                loadTeachableMachineModel(el.modelUrlInput.value);
            });

            // Allow hitting Enter key in input field to load
            el.modelUrlInput.addEventListener("keydown", (e) => {
                if (e.key === "Enter") {
                    loadTeachableMachineModel(el.modelUrlInput.value);
                }
            });
        }

        // Initialize UI Elements & default configurations on script load
        window.onload = function() {
            refreshIcons();
            setupInteractionHandlers();
            
            // Auto-load default model on startup if a URL exists
            const startupUrl = el.modelUrlInput.value;
            if (startupUrl && startupUrl.trim() !== "") {
                loadTeachableMachineModel(startupUrl);
            } else {
                // Stay in an idle state waiting for the user to paste an English model
                el.statusDot.className = "w-2.5 h-2.5 rounded-full bg-slate-500 animate-none";
                el.statusText.innerText = "AWAITING MODEL URL";
            }
        };
    </script>
</body>
</html>
