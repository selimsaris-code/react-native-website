<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>FIYATGORSLM - Ürün Arama</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/quagga/0.12.1/quagga.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 10px;
            touch-action: manipulation;
        }

        .container {
            max-width: 100%;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        /* Şifre ekranı stilleri */
        #passwordScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            padding: 20px;
        }

        .password-box {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
            width: 100%;
            max-width: 350px;
        }

        .password-box h2 {
            color: #e74c3c;
            margin-bottom: 20px;
            font-size: 1.5em;
        }

        .password-input {
            width: 100%;
            padding: 15px;
            margin: 15px 0;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 18px;
            text-align: center;
            background: #f8f9fa;
        }

        .password-btn {
            background: #3498db;
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
        }

        /* Başlık bölümü */
        .header {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            padding: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .header-title {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .turk-bayragi {
            font-size: 1.8em;
        }

        .designer-info {
            font-size: 0.8em;
            opacity: 0.9;
        }

        /* Kontrol bölümü */
        .controls {
            padding: 15px;
            background: #f8f9fa;
            border-bottom: 1px solid #ddd;
        }

        .file-section {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-bottom: 15px;
        }

        .btn {
            padding: 12px 16px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
            font-size: 14px;
            min-height: 44px;
        }

        .btn-primary { background: #3498db; color: white; }
        .btn-success { background: #27ae60; color: white; }
        .btn-warning { background: #f39c12; color: white; }
        .btn-danger { background: #e74c3c; color: white; }
        .btn-info { background: #17a2b8; color: white; }

        .btn:active {
            transform: scale(0.98);
        }

        .btn:disabled {
            background: #95a5a6;
            cursor: not-allowed;
            transform: none;
        }

        /* Arama bölümü - TEK SIRA */
        .search-section {
            display: flex;
            gap: 8px;
            align-items: stretch;
            width: 100%;
        }

        .search-input {
            flex: 1;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            background: white;
            min-height: 44px;
        }

        .search-buttons {
            display: flex;
            gap: 8px;
        }

        .search-buttons .btn {
            white-space: nowrap;
            min-width: 70px;
        }

        /* Alt butonlar */
        .action-buttons {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .action-buttons .btn {
            flex: 1;
            min-width: 0;
        }

        /* Barkod Okuyucu Bölümü */
        .barcode-section {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: black;
            z-index: 1000;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        #barcode-scanner {
            width: 100%;
            height: 60%;
            background: #000;
            border-radius: 10px;
            overflow: hidden;
            position: relative;
            max-width: 500px;
        }

        #barcode-scanner video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .scanner-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 3px solid #3498db;
            pointer-events: none;
        }

        .scanner-line {
            position: absolute;
            width: 100%;
            height: 3px;
            background: #e74c3c;
            animation: scan 2s infinite linear;
            box-shadow: 0 0 10px #e74c3c;
        }

        @keyframes scan {
            0% { top: 0; }
            50% { top: 100%; }
            100% { top: 0; }
        }

        .barcode-controls {
            display: flex;
            gap: 15px;
            margin-top: 20px;
            width: 100%;
            max-width: 500px;
            justify-content: center;
        }

        .barcode-controls .btn {
            flex: 1;
            max-width: 200px;
            font-size: 16px;
            padding: 15px;
        }

        .barcode-info {
            color: white;
            text-align: center;
            margin-bottom: 20px;
            font-size: 18px;
            font-weight: bold;
        }

        /* Sonuçlar tablosu */
        .results {
            padding: 15px;
            max-height: 400px;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
        }

        .results-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 14px;
        }

        .results-table th,
        .results-table td {
            padding: 10px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        .results-table th {
            background: #34495e;
            color: white;
            position: sticky;
            top: 0;
            font-size: 12px;
        }

        .not-found {
            background: #e74c3c !important;
            color: white;
            text-align: center;
            font-weight: bold;
        }

        .product-row:active {
            background-color: #f0f0f0;
        }

        /* Durum çubuğu */
        .status-bar {
            padding: 10px 15px;
            background: #ecf0f1;
            border-top: 1px solid #bdc3c7;
            font-size: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .data-info {
            font-size: 11px;
            color: #7f8c8d;
        }

        /* Güncelleme butonu için özel stil */
        .update-section {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 5px;
            padding: 10px;
            margin-top: 10px;
            display: none;
        }

        .update-section.active {
            display: block;
        }

        /* Excel format bilgisi */
        .format-info {
            background: #e8f4fd;
            border: 1px solid #b6e0ff;
            border-radius: 5px;
            padding: 10px;
            margin-top: 10px;
            font-size: 12px;
            color: #2c3e50;
        }

        .format-info h4 {
            margin: 0 0 8px 0;
            color: #3498db;
        }

        .format-info ul {
            margin: 0;
            padding-left: 20px;
        }

        /* Uyarı mesajı */
        .warning-message {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 5px;
            padding: 10px;
            margin-top: 10px;
            font-size: 12px;
            color: #856404;
            text-align: center;
        }

        /* Yükleme animasyonu */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid #f3f3f3;
            border-top: 3px solid #3498db;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Mobile optimizasyon */
        @media (max-width: 480px) {
            .search-section {
                flex-direction: column;
            }
            
            .search-buttons {
                width: 100%;
            }
            
            .search-buttons .btn {
                flex: 1;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .btn {
                font-size: 13px;
                padding: 10px 12px;
            }

            #barcode-scanner {
                height: 50%;
            }
        }
    </style>
</head>
<body>
    <!-- Şifre Ekranı -->
    <div id="passwordScreen">
        <div class="password-box">
            <h2>🔒 FIYATGORSLM</h2>
            <p>Lütfen şifrenizi giriniz</p>
            <input type="password" id="passwordInput" class="password-input" placeholder="Şifre" maxlength="4" inputmode="numeric">
            <button onclick="checkPassword()" class="password-btn">Giriş Yap</button>
            <p style="margin-top: 15px; font-size: 12px; color: #666;">Varsayılan şifre: 4242</p>
        </div>
    </div>

    <!-- Ana Uygulama -->
    <div class="container" id="mainApp" style="display: none;">
        <!-- Başlık -->
        <div class="header">
            <div class="header-title">
                <span class="turk-bayragi">🇹🇷</span>
                <div>
                    <h1>FIYATGORSLM</h1>
                    <div class="designer-info">Dizayn By: S.SARI (5305678916)📋 ExcelFormatı:Barkod, Ürün İsmi,Fiyat olacak</div>
                </div>
            </div>
        </div>

        <!-- Kontroller -->
        <div class="controls">
            <!-- Dosya Bilgisi -->
            <div class="file-section">
                </div>

                <!-- Büyük Dosya Uyarısı -->
                <div class="warning-message" id="sizeWarning" style="display: none;">
                    ⚠️ Büyük dosya algılandı! Sadece ilk 100.000 kayıt yüklenecek.
                </div>

                <!-- Arama Bölümü - TEK SIRA -->
                <div class="search-section">
                    <input type="text" id="searchInput" class="search-input" placeholder="Barkod veya ürün adı..." disabled inputmode="search">
                    <div class="search-buttons">
                        <button class="btn btn-primary" onclick="searchProduct()" id="searchBtn" disabled>Ara</button>
                        <button class="btn btn-success" id="barcodeBtn" onclick="startBarcodeScanner()" disabled>TARA</button>
                    </div>
                </div>

                <!-- Alt Butonlar -->
                <div class="action-buttons">
                    <button class="btn btn-primary" id="firstLoadBtn" onclick="showFileInput()">Excel Yükle</button>
                    <button class="btn btn-warning" id="updateBtn" onclick="showUpdateSection()" disabled>Güncelle</button>
                    <button class="btn btn-info" onclick="searchGoogle()" id="googleBtn" disabled>Google</button>
                    <button class="btn btn-danger" onclick="clearAllData()" id="clearBtn">Temizle</button>
                </div>
            </div>

            <!-- Güncelleme Bölümü -->
            <div class="update-section" id="updateSection">
                <div style="display: flex; flex-direction: column; gap: 10px;">
                    <input type="file" id="fileInput" accept=".xlsx,.xls" style="display: none;">
                    <button class="btn btn-warning" onclick="document.getElementById('fileInput').click()">Yeni Excel Seç</button>
                    <span id="newFileName" style="color: #e67e22; font-weight: bold; text-align: center; font-size: 14px;"></span>
                    <div style="display: flex; gap: 8px;">
                        <button class="btn btn-success" onclick="updateExcelData()">Onayla</button>
                        <button class="btn btn-danger" onclick="hideUpdateSection()">İptal</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Barkod Okuyucu Bölümü -->
        <div class="barcode-section" id="barcodeSection">
            <div class="barcode-info">Barkodu kameraya tutun</div>
            <div id="barcode-scanner">
                <div class="scanner-overlay">
                    <div class="scanner-line"></div>
                </div>
            </div>
            <div class="barcode-controls">
                <button class="btn btn-danger" onclick="stopBarcodeScanner()">KAPAT</button>
            </div>
            <div id="barcode-result" style="color: #27ae60; font-weight: bold; text-align: center; font-size: 16px; margin-top: 15px;"></div>
        </div>

        <!-- Sonuçlar -->
        <div class="results">
            <table class="results-table" id="resultsTable">
                <thead>
                    <tr>
                        <th width="120">Barkod</th>
                        <th>Ürün İsmi</th>
                        <th width="80">Fiyat</th>
                    </tr>
                </thead>
                <tbody id="resultsBody">
                    <tr>
                        <td colspan="3" style="text-align: center; color: #7f8c8d; padding: 40px;">
                            Excel dosyası yüklenmedi veya arama yapılmadı
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- Durum Çubuğu -->
        <div class="status-bar" id="statusBar">
            <span id="statusText">Excel dosyası yüklenmedi</span>
            <span class="data-info" id="dataInfo">0 ürün</span>
        </div>
    </div>

    <script>
        // Global değişkenler
        let excelData = [];
        let currentFileName = '';
        let isDataLoaded = false;
        let isScannerActive = false;
        const MAX_RECORDS = 100000; // 100.000 kayıt limiti

        // Sayfa yüklendiğinde
        window.addEventListener('load', function() {
            document.getElementById('passwordInput').focus();
            checkStoredData();
            
            // Android için touch event optimizasyonu
            document.addEventListener('touchstart', function() {}, {passive: true});
        });

        // Kayıtlı verileri kontrol et
        function checkStoredData() {
            const storedFileName = localStorage.getItem('fiyatgorslm_file_name');
            const storedDataLength = localStorage.getItem('fiyatgorslm_data_length');
            
            if (storedFileName && storedDataLength) {
                try {
                    currentFileName = storedFileName;
                    isDataLoaded = true;
                    
                    // UI'ı güncelle
                    document.getElementById('updateBtn').disabled = false;
                    document.getElementById('barcodeBtn').disabled = false;
                    document.getElementById('searchInput').disabled = false;
                    document.getElementById('searchBtn').disabled = false;
                    document.getElementById('googleBtn').disabled = false;
                    document.getElementById('firstLoadBtn').style.display = 'none';
                    
                    updateDataInfo();
                    updateStatus(`Kayıtlı veriler yüklendi: ${currentFileName} (${storedDataLength} ürün)`);
                } catch (error) {
                    console.error('Kayıtlı veriler yüklenirken hata:', error);
                    clearStorage();
                }
            }
        }

        // localStorage'ı temizle
        function clearStorage() {
            localStorage.removeItem('fiyatgorslm_excel_data');
            localStorage.removeItem('fiyatgorslm_file_name');
            localStorage.removeItem('fiyatgorslm_data_length');
            excelData = [];
            isDataLoaded = false;
            updateStatus('Önbellek temizlendi, lütfen Excel yükleyin');
        }

        // Tüm verileri temizle
        function clearAllData() {
            if (confirm('Tüm veriler silinecek. Emin misiniz?')) {
                clearStorage();
                location.reload();
            }
        }

        // Barkod taramayı başlat - ANDROID UYUMLU
        function startBarcodeScanner() {
            // Kamera bölümünü göster
            document.getElementById('barcodeSection').style.display = 'flex';
            document.getElementById('barcode-result').textContent = 'Kamera başlatılıyor...';
            
            // Quagga'yı başlat
            initializeQuagga();
        }

        // Quagga'yı başlat - ANDROID UYUMLU
        function initializeQuagga() {
            if (isScannerActive) return;

            // Android tarayıcı uyumluluğu için basitleştirilmiş config
            const config = {
                inputStream: {
                    name: "Live",
                    type: "LiveStream",
                    target: document.querySelector('#barcode-scanner'),
                    constraints: {
                        width: { min: 640 },
                        height: { min: 480 },
                        aspectRatio: { min: 1, max: 2 },
                        facingMode: "environment",
                        frameRate: { ideal: 30, max: 30 }
                    }
                },
                decoder: {
                    readers: [
                        "ean_reader",
                        "ean_8_reader", 
                        "code_128_reader",
                        "upc_reader",
                        "upc_e_reader"
                    ]
                },
                locator: {
                    patchSize: "medium",
                    halfSample: true
                },
                locate: true,
                numOfWorkers: 2, // Android için düşük sayı
                frequency: 10 // Daha düşük frekans
            };

            Quagga.init(config, function(err) {
                if (err) {
                    console.error('Quagga başlatma hatası:', err);
                    document.getElementById('barcode-result').textContent = 'Kamera başlatılamadı! Lütfen tarayıcı izinlerini kontrol edin.';
                    updateStatus('Kamera başlatılamadı', true);
                    
                    // Alternatif kamera erişimi
                    setTimeout(() => {
                        tryAlternativeCamera();
                    }, 2000);
                    return;
                }
                
                Quagga.start();
                isScannerActive = true;
                document.getElementById('barcode-result').textContent = 'Barkodu kameraya tutun...';
                updateStatus('Barkod tarama başlatıldı');
            });

            Quagga.onDetected(function(result) {
                if (result && result.codeResult) {
                    const code = result.codeResult.code;
                    handleBarcodeDetected(code);
                }
            });

            Quagga.onProcessed(function(result) {
                if (result) {
                    // Tarama durumu güncelleme
                }
            });
        }

        // Alternatif kamera denemesi
        function tryAlternativeCamera() {
            const config = {
                inputStream: {
                    name: "Live",
                    type: "LiveStream",
                    target: document.querySelector('#barcode-scanner'),
                    constraints: {
                        width: { min: 320 },
                        height: { min: 240 },
                        facingMode: "user", // Ön kamera
                        frameRate: { ideal: 15, max: 15 }
                    }
                },
                decoder: {
                    readers: ["code_128_reader", "ean_reader"]
                },
                numOfWorkers: 1
            };

            Quagga.init(config, function(err) {
                if (err) {
                    document.getElementById('barcode-result').textContent = 'Kamera erişimi sağlanamadı!';
                    return;
                }
                Quagga.start();
                isScannerActive = true;
                document.getElementById('barcode-result').textContent = 'Barkodu kameraya tutun...';
            });
        }

        // Barkod algılandığında
        function handleBarcodeDetected(barcode) {
            document.getElementById('barcode-result').textContent = `✔ Okundu: ${barcode}`;
            
            // Barkodu arama kutusuna yaz
            document.getElementById('searchInput').value = barcode;
            
            // 1 saniye bekle ve otomatik işlem yap
            setTimeout(() => {
                searchProduct();
                stopBarcodeScanner();
                updateStatus(`Barkod: ${barcode} - Arama yapıldı`);
            }, 1000);
        }

        // Barkod taramayı durdur
        function stopBarcodeScanner() {
            if (isScannerActive) {
                Quagga.stop();
                isScannerActive = false;
            }
            
            document.getElementById('barcodeSection').style.display = 'none';
            document.getElementById('barcode-result').textContent = '';
        }

        // İlk Excel yükleme butonu
        function showFileInput() {
            document.getElementById('fileInput').click();
        }

        // Güncelleme bölümünü göster
        function showUpdateSection() {
            document.getElementById('updateSection').classList.add('active');
        }

        // Güncelleme bölümünü gizle
        function hideUpdateSection() {
            document.getElementById('updateSection').classList.remove('active');
            document.getElementById('newFileName').textContent = '';
        }

        // Dosya seçildiğinde
        document.getElementById('fileInput').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                document.getElementById('newFileName').textContent = `Seçildi: ${file.name}`;
                
                // Dosya boyutu kontrolü
                if (file.size > 10 * 1024 * 1024) { // 10MB'den büyükse
                    document.getElementById('sizeWarning').style.display = 'block';
                } else {
                    document.getElementById('sizeWarning').style.display = 'none';
                }
                
                if (!isDataLoaded) {
                    loadExcelFile(file, true);
                }
            }
        });

        // Veri bilgisini güncelle
        function updateDataInfo() {
            const dataInfo = document.getElementById('dataInfo');
            dataInfo.textContent = `${excelData.length} ürün`;
            
            const statusText = document.getElementById('statusText');
            if (excelData.length > 0) {
                statusText.textContent = `Hazır: ${currentFileName}`;
            } else {
                statusText.textContent = 'Excel yüklenmedi';
            }
        }

        // Şifre kontrolü
        function checkPassword() {
            const password = document.getElementById('passwordInput').value;
            if (password === '4242') {
                document.getElementById('passwordScreen').style.display = 'none';
                document.getElementById('mainApp').style.display = 'block';
                
                if (isDataLoaded) {
                    updateStatus(`Hoş geldiniz! ${currentFileName}`);
                } else {
                    updateStatus('Excel dosyası yükleyin');
                }
            } else {
                alert('Geçersiz şifre! Varsayılan şifre: 4242');
                document.getElementById('passwordInput').value = '';
                document.getElementById('passwordInput').focus();
            }
        }

        // Enter tuşu ile şifre girişi
        document.getElementById('passwordInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                checkPassword();
            }
        });

        // Durum güncelleme
        function updateStatus(message, isError = false) {
            const statusText = document.getElementById('statusText');
            statusText.textContent = message;
            statusText.style.color = isError ? '#e74c3c' : '#2c3e50';
        }

        // Excel dosyasını yükle - 100.000 KAYIT DESTEĞİ
        function loadExcelFile(file, isFirstLoad = false) {
            const reader = new FileReader();
            
            // Yükleme durumunu göster
            updateStatus('Excel dosyası yükleniyor...');
            
            reader.onload = function(e) {
                try {
                    const data = new Uint8Array(e.target.result);
                    const workbook = XLSX.read(data, { type: 'array' });
                    
                    const firstSheetName = workbook.SheetNames[0];
                    const worksheet = workbook.Sheets[firstSheetName];
                    
                    // Excel verisini JSON'a çevir
                    let jsonData;
                    
                    try {
                        jsonData = XLSX.utils.sheet_to_json(worksheet, { 
                            header: ['barkod', 'isim', 'fiyat'],
                            range: 0,
                            defval: ""
                        });
                    } catch (error) {
                        jsonData = XLSX.utils.sheet_to_json(worksheet, { 
                            header: 0,
                            defval: ""
                        });
                    }
                    
                    // Verileri işle
                    if (jsonData && jsonData.length > 0) {
                        excelData = [];
                        
                        const firstRow = jsonData[0];
                        const hasHeaders = typeof firstRow === 'object' && 
                                          (firstRow.barkod !== undefined || 
                                           firstRow.Barkod !== undefined ||
                                           firstRow.BARKOD !== undefined);
                        
                        let recordCount = 0;
                        let processedCount = 0;
                        
                        if (hasHeaders) {
                            // Başlıklı format
                            for (let i = 0; i < jsonData.length; i++) {
                                if (recordCount >= MAX_RECORDS) break;
                                
                                const row = jsonData[i];
                                const barkod = String(row.barkod || row.Barkod || row.BARKOD || '').trim();
                                const isim = String(row.isim || row.Isim || row.ISIM || row.Ürün || row.urun || '').trim();
                                const fiyat = String(row.fiyat || row.Fiyat || row.FIYAT || row.fiat || '').trim();
                                
                                if (barkod && isim) {
                                    excelData.push({ barkod, isim, fiyat });
                                    recordCount++;
                                }
                                processedCount++;
                                
                                // Her 1000 kayıtta bir durum güncelle
                                if (processedCount % 1000 === 0) {
                                    updateStatus(`${processedCount} kayıt işlendi...`);
                                }
                            }
                        } else {
                            // Başlıksız format
                            for (let i = 0; i < jsonData.length; i++) {
                                if (recordCount >= MAX_RECORDS) break;
                                
                                const row = jsonData[i];
                                if (Array.isArray(row) && row.length >= 3) {
                                    const barkod = String(row[0] || '').trim();
                                    const isim = String(row[1] || '').trim();
                                    const fiyat = String(row[2] || '').trim();
                                    
                                    if (barkod && isim) {
                                        excelData.push({ barkod, isim, fiyat });
                                        recordCount++;
                                    }
                                }
                                processedCount++;
                                
                                // Her 1000 kayıtta bir durum güncelle
                                if (processedCount % 1000 === 0) {
                                    updateStatus(`${processedCount} kayıt işlendi...`);
                                }
                            }
                        }
                        
                        console.log('İşlenen veri sayısı:', excelData.length);
                        
                        if (excelData.length === 0) {
                            throw new Error('Excel dosyasında uygun veri bulunamadı');
                        }
                        
                        // ÖZET BİLGİLERİ KAYDET
                        try {
                            localStorage.setItem('fiyatgorslm_file_name', file.name);
                            localStorage.setItem('fiyatgorslm_data_length', excelData.length.toString());
                        } catch (storageError) {
                            console.warn('LocalStorage dolu, sadece bellek kullanılacak');
                        }
                        
                        currentFileName = file.name;
                        isDataLoaded = true;
                        
                        // UI'ı etkinleştir
                        document.getElementById('updateBtn').disabled = false;
                        document.getElementById('barcodeBtn').disabled = false;
                        document.getElementById('searchInput').disabled = false;
                        document.getElementById('searchBtn').disabled = false;
                        document.getElementById('googleBtn').disabled = false;
                        document.getElementById('firstLoadBtn').style.display = 'none';
                        
                        updateDataInfo();
                        
                        const successMessage = excelData.length >= MAX_RECORDS ? 
                            `Başarıyla yüklendi: ${file.name} (İlk ${MAX_RECORDS} kayıt)` :
                            `Başarıyla yüklendi: ${file.name} (${excelData.length} ürün)`;
                            
                        updateStatus(successMessage);
                        
                    } else {
                        throw new Error('Excel dosyası boş veya uygun formatta değil');
                    }
                    
                } catch (error) {
                    console.error('Excel okuma hatası:', error);
                    updateStatus(`Excel okunamadı: ${error.message}`, true);
                    displaySampleData();
                }
            };
            
            reader.onerror = function() {
                updateStatus('Dosya okunamadı! Dosyayı kontrol edin.', true);
            };
            
            reader.readAsArrayBuffer(file);
        }

        // Örnek veri göster
        function displaySampleData() {
            const resultsBody = document.getElementById('resultsBody');
            resultsBody.innerHTML = `
                <tr>
                    <td colspan="3" style="text-align: center; color: #e74c3c; padding: 20px;">
                        <strong>Excel yüklenemedi!</strong><br>
                        <small>Lütfen formatı kontrol edin</small>
                    </td>
                </tr>
            `;
        }

        // Excel verilerini güncelle
        function updateExcelData() {
            const fileInput = document.getElementById('fileInput');
            if (fileInput.files.length > 0) {
                const file = fileInput.files[0];
                loadExcelFile(file, false);
                hideUpdateSection();
            } else {
                updateStatus('Önce dosya seçin!', true);
            }
        }

        // Ürün ara
        function searchProduct() {
            const searchTerm = document.getElementById('searchInput').value.trim();
            
            if (!searchTerm) {
                updateStatus('Arama terimi girin!', true);
                return;
            }
            
            if (excelData.length === 0) {
                updateStatus('Önce Excel yükleyin!', true);
                return;
            }
            
            const results = excelData.filter(item => {
                const barkodMatch = item.barkod.includes(searchTerm);
                const isimMatch = item.isim.toLowerCase().includes(searchTerm.toLowerCase());
                return barkodMatch || isimMatch;
            });
            
            displayResults(results);
            
            if (results.length === 0) {
                updateStatus('Ürün bulunamadı!', true);
            } else {
                updateStatus(`${results.length} ürün bulundu`);
            }
        }

        // Sonuçları göster
        function displayResults(results) {
            const resultsBody = document.getElementById('resultsBody');
            resultsBody.innerHTML = '';
            
            if (results.length === 0) {
                resultsBody.innerHTML = `
                    <tr class="not-found">
                        <td colspan="3">BULUNAMADI</td>
                    </tr>
                `;
                return;
            }
            
            // Maksimum 100 sonuç göster
            const displayResults = results.slice(0, 100);
            
            displayResults.forEach(item => {
                const row = document.createElement('tr');
                row.className = 'product-row';
                row.innerHTML = `
                    <td>${formatBarkod(item.barkod)}</td>
                    <td>${item.isim}</td>
                    <td><strong>${formatFiyat(item.fiyat)}</strong></td>
                `;
                resultsBody.appendChild(row);
            });
            
            if (results.length > 100) {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td colspan="3" style="text-align: center; color: #7f8c8d; font-style: italic;">
                        ... ve ${results.length - 100} daha fazla sonuç
                    </td>
                `;
                resultsBody.appendChild(row);
            }
        }

        // Barkod formatlama
        function formatBarkod(barkod) {
            return barkod;
        }

        // Fiyat formatlama
        function formatFiyat(fiyat) {
            if (!fiyat) return '-';
            if (fiyat.toLowerCase().includes('tl') || fiyat.includes('₺')) {
                return fiyat;
            }
            const num = parseFloat(fiyat.replace(',', '.').replace(/[^\d.-]/g, ''));
            if (!isNaN(num) && isFinite(num)) {
                return num.toFixed(2) + ' TL';
            }
            return fiyat + ' TL';
        }

        // Google'da ara
        function searchGoogle() {
            const searchTerm = document.getElementById('searchInput').value.trim();
            if (searchTerm) {
                const url = `https://www.google.com/search?tbm=shop&q=${encodeURIComponent(searchTerm)}`;
                window.open(url, '_blank');
            } else {
                updateStatus('Google için ürün adı girin!', true);
            }
        }

        // Enter tuşu ile arama
        document.getElementById('searchInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                searchProduct();
            }
        });

        // Sayfa kapatılırken barkod taramayı durdur
        window.addEventListener('beforeunload', function() {
            if (isScannerActive) {
                Quagga.stop();
            }
        });

        // Android tarayıcı uyumluluğu için ek önlemler
        document.addEventListener('DOMContentLoaded', function() {
            // Tarayıcı tespiti
            const isAndroid = /Android/i.test(navigator.userAgent);
            if (isAndroid) {
                console.log('Android tarayıcı tespit edildi');
            }
        });
    </script>
</body>
</html>
