<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>APK Хаб | Загрузка и хранение</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Roboto, system-ui, sans-serif; }

        body {
            background: #0b0f18;
            background-image: radial-gradient(circle at 10% 20%, rgba(37, 99, 235, 0.1) 0%, transparent 40%),
                              radial-gradient(circle at 90% 80%, rgba(124, 58, 237, 0.08) 0%, transparent 45%);
            min-height: 100vh;
            color: #eef2f9;
            padding: 1.5rem;
        }

        .app { max-width: 1200px; margin: 0 auto; display: flex; flex-direction: column; min-height: calc(100vh - 3rem); }

        .top-bar { display: flex; align-items: center; justify-content: space-between; padding: 1rem 0 2rem; gap: 1rem; flex-wrap: wrap; }

        .brand { display: flex; align-items: center; gap: 0.8rem; }
        .brand-icon {
            font-size: 2rem;
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
            filter: drop-shadow(0 0 10px rgba(59, 130, 246, 0.5));
        }
        .brand h1 {
            font-size: 1.7rem; font-weight: 700;
            background: linear-gradient(to right, #e0e7ff, #a5b4fc);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
        }

        .upload-btn {
            background: linear-gradient(135deg, #2563eb, #4f46e5);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: white; padding: 0.85rem 1.8rem; border-radius: 60px;
            font-weight: 600; font-size: 0.95rem;
            display: inline-flex; align-items: center; gap: 0.6rem;
            cursor: pointer; transition: all 0.2s ease;
            box-shadow: 0 8px 20px -6px rgba(37, 99, 235, 0.6);
        }
        .upload-btn:hover { transform: translateY(-2px); box-shadow: 0 14px 28px -8px rgba(37, 99, 235, 0.8); }
        .upload-btn:active { transform: translateY(0); }

        .files-section { flex: 1; }
        .section-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 0.8rem; }
        .section-header h2 { font-size: 1.3rem; font-weight: 600; color: #cbd5e1; display: flex; align-items: center; gap: 0.6rem; }
        .section-header h2 i { color: #3b82f6; }
        .count-badge {
            background: rgba(59, 130, 246, 0.15); border: 1px solid rgba(59, 130, 246, 0.3);
            color: #93c5fd; padding: 0.15rem 0.8rem; border-radius: 30px; font-size: 0.8rem; font-weight: 500;
        }
        .clear-all {
            background: transparent; border: 1px solid #2e3f5e; color: #9bb1d6;
            padding: 0.45rem 1.1rem; border-radius: 30px; font-size: 0.8rem;
            cursor: pointer; transition: all 0.2s;
            display: inline-flex; align-items: center; gap: 0.4rem;
        }
        .clear-all:hover { background: #1e2b41; border-color: #ef4444; color: #fca5a5; }

        .files-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 1.2rem; }

        .file-card {
            background: rgba(20, 26, 38, 0.85);
            backdrop-filter: blur(8px);
            border: 1px solid #25334d; border-radius: 1.5rem;
            padding: 1.4rem; display: flex; flex-direction: column;
            transition: all 0.25s ease; position: relative; overflow: hidden;
            animation: cardIn 0.3s ease;
        }
        @keyframes cardIn { from { opacity: 0; transform: scale(0.96) translateY(10px); } to { opacity: 1; transform: scale(1) translateY(0); } }
        .file-card::before {
            content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
            background: linear-gradient(90deg, #2563eb, #7c3aed); opacity: 0; transition: opacity 0.25s;
        }
        .file-card:hover { border-color: #3b82f6; transform: translateY(-4px); box-shadow: 0 20px 40px -12px rgba(37, 99, 235, 0.35); }
        .file-card:hover::before { opacity: 1; }

        .file-card-header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 1rem; }
        .file-apk-icon {
            width: 3rem; height: 3rem; border-radius: 0.9rem;
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.25), rgba(124, 58, 237, 0.25));
            border: 1px solid rgba(59, 130, 246, 0.3);
            display: flex; align-items: center; justify-content: center;
            font-size: 1.5rem; color: #60a5fa; flex-shrink: 0;
        }
        .file-remove {
            background: transparent; border: none; color: #4b5e7e; cursor: pointer;
            font-size: 0.95rem; padding: 0.4rem; border-radius: 50%;
            width: 2rem; height: 2rem; display: flex; align-items: center; justify-content: center;
            transition: all 0.2s;
        }
        .file-remove:hover { background: rgba(239, 68, 68, 0.15); color: #f87171; }

        .file-card .file-name {
            font-weight: 600; font-size: 1rem; color: #e2e8f0;
            word-break: break-word; line-height: 1.35; margin-bottom: 0.5rem;
            display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
        }
        .file-card .file-meta { display: flex; flex-wrap: wrap; gap: 0.6rem; font-size: 0.75rem; color: #7d91b8; margin-bottom: 1rem; }
        .file-meta-item { display: flex; align-items: center; gap: 0.3rem; }
        .file-meta-item i { font-size: 0.7rem; color: #5f7aaf; }

        .file-badge {
            position: absolute; top: 1.2rem; right: 3.2rem;
            font-size: 0.65rem; background: rgba(74, 222, 128, 0.12); color: #4ade80;
            border: 1px solid rgba(74, 222, 128, 0.3);
            padding: 0.15rem 0.6rem; border-radius: 30px; font-weight: 500;
            display: flex; align-items: center; gap: 0.25rem;
        }

        .download-btn {
            margin-top: auto;
            background: rgba(59, 130, 246, 0.12);
            border: 1px solid rgba(59, 130, 246, 0.35);
            color: #93c5fd; padding: 0.6rem 1rem; border-radius: 40px;
            font-size: 0.85rem; font-weight: 500; cursor: pointer;
            display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem;
            transition: all 0.2s;
        }
        .download-btn:hover { background: rgba(37, 99, 235, 0.3); border-color: #60a5fa; color: white; }
        .download-btn:disabled { opacity: 0.5; cursor: wait; }

        .empty-state {
            text-align: center; padding: 4rem 1.5rem;
            background: rgba(15, 23, 42, 0.4);
            border: 2px dashed #25334d; border-radius: 2rem;
            grid-column: 1 / -1;
        }
        .empty-state i { font-size: 4rem; color: #2e4468; margin-bottom: 1.2rem; display: inline-block; }
        .empty-state h3 { font-size: 1.3rem; color: #94a3b8; margin-bottom: 0.5rem; }
        .empty-state p { color: #5b6f92; font-size: 0.9rem; margin-bottom: 1.5rem; }

        .modal-overlay {
            position: fixed; inset: 0; background: rgba(5, 10, 20, 0.75);
            backdrop-filter: blur(8px); display: none;
            align-items: center; justify-content: center;
            padding: 1.5rem; z-index: 1000;
            animation: fadeIn 0.2s ease;
        }
        .modal-overlay.active { display: flex; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .modal {
            background: #141a26; border: 1px solid #2e3f5e; border-radius: 2rem;
            padding: 2rem; width: 100%; max-width: 520px; position: relative;
            box-shadow: 0 40px 80px -20px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(59, 130, 246, 0.15) inset;
            animation: modalIn 0.25s cubic-bezier(0.16, 1, 0.3, 1);
        }
        @keyframes modalIn { from { opacity: 0; transform: scale(0.95) translateY(15px); } to { opacity: 1; transform: scale(1) translateY(0); } }

        .modal-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.5rem; }
        .modal-header h3 { font-size: 1.25rem; font-weight: 600; color: #e2e8f0; display: flex; align-items: center; gap: 0.6rem; }
        .modal-header h3 i { color: #3b82f6; }
        .modal-close {
            background: transparent; border: 1px solid #2e3f5e; color: #9bb1d6;
            width: 2.2rem; height: 2.2rem; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            cursor: pointer; transition: all 0.2s;
        }
        .modal-close:hover { background: rgba(239, 68, 68, 0.15); border-color: #ef4444; color: #f87171; }

        .drop-zone {
            background: rgba(15, 23, 42, 0.6); border: 2px dashed #2d3b5a;
            border-radius: 1.5rem; padding: 2.2rem 1.2rem; text-align: center;
            cursor: pointer; transition: all 0.25s ease; position: relative;
        }
        .drop-zone:hover { border-color: #3b82f6; background: rgba(30, 41, 59, 0.7); box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15); }
        .drop-zone.drag-over { border-color: #60a5fa; background: rgba(37, 99, 235, 0.15); box-shadow: 0 0 0 5px rgba(59, 130, 246, 0.3); }
        .drop-zone i { font-size: 2.8rem; color: #3b82f6; margin-bottom: 0.8rem; display: inline-block; transition: transform 0.2s; }
        .drop-zone:hover i { transform: translateY(-5px); }
        .drop-zone h4 { font-size: 1.1rem; color: #e2e8f0; margin-bottom: 0.4rem; }
        .drop-zone p { color: #8b9dc3; font-size: 0.85rem; }
        .drop-zone .file-info { font-size: 0.75rem; color: #5f7aaf; margin-top: 0.8rem; display: flex; align-items: center; justify-content: center; gap: 0.4rem; }

        .browse-btn {
            background: #1e2b41; border: 1px solid #315085; color: #d0e0ff;
            padding: 0.6rem 1.6rem; border-radius: 60px; font-weight: 500; font-size: 0.9rem;
            display: inline-flex; align-items: center; gap: 0.5rem;
            margin-top: 1rem; cursor: pointer; transition: all 0.2s;
        }
        .browse-btn:hover { background: #2a3d5c; border-color: #4f7edb; color: white; }
        .hidden-input { display: none; }

        .progress-container { margin-top: 1.2rem; display: none; }
        .progress-header { display: flex; justify-content: space-between; font-size: 0.85rem; color: #b7c9e8; margin-bottom: 0.5rem; font-weight: 500; }
        .progress-header span:first-child { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 70%; }
        .progress-bar-bg { height: 0.55rem; background: #1e2a3d; border-radius: 40px; overflow: hidden; border: 1px solid #2e3f5e; }
        .progress-bar-fill {
            height: 100%; width: 0%;
            background: linear-gradient(90deg, #2563eb, #3b82f6, #7c3aed);
            border-radius: 40px; transition: width 0.15s ease; box-shadow: 0 0 10px #3b82f6;
        }

        @media (max-width: 600px) {
            body { padding: 1rem; }
            .brand h1 { font-size: 1.3rem; }
            .brand-icon { font-size: 1.6rem; }
            .upload-btn { padding: 0.7rem 1.3rem; font-size: 0.85rem; }
            .files-grid { grid-template-columns: 1fr; }
            .modal { padding: 1.5rem; }
        }
    </style>
</head>
<body>
    <div class="app">
        <header class="top-bar">
            <div class="brand">
                <div class="brand-icon"><i class="fab fa-android"></i></div>
                <h1>APK Хаб</h1>
            </div>
            <button class="upload-btn" id="openUploadBtn">
                <i class="fas fa-cloud-upload-alt"></i> Загрузить APK
            </button>
        </header>

        <main class="files-section">
            <div class="section-header">
                <h2>
                    <i class="fas fa-folder-open"></i> Мои APK
                    <span class="count-badge" id="fileCount">0</span>
                </h2>
                <button class="clear-all" id="clearAllBtn">
                    <i class="fas fa-trash-alt"></i> Очистить всё
                </button>
            </div>
            <div class="files-grid" id="filesGrid"></div>
        </main>
    </div>

    <div class="modal-overlay" id="modalOverlay">
        <div class="modal">
            <div class="modal-header">
                <h3><i class="fas fa-upload"></i> Загрузка APK</h3>
                <button class="modal-close" id="closeModalBtn" aria-label="Закрыть">
                    <i class="fas fa-times"></i>
                </button>
            </div>

            <div class="drop-zone" id="dropZone">
                <i class="fas fa-cloud-upload-alt"></i>
                <h4>Перетащите .apk сюда</h4>
                <p>или выберите файл на устройстве</p>
                <div class="browse-btn" id="browseBtn">
                    <i class="fas fa-folder-open"></i> Обзор файлов
                </div>
                <div class="file-info">
                    <i class="fas fa-info-circle"></i> Только файлы .apk
                </div>
                <input type="file" id="fileInput" class="hidden-input" accept=".apk,application/vnd.android.package-archive">
            </div>

            <div class="progress-container" id="progressContainer">
                <div class="progress-header">
                    <span id="progressFileName">загрузка...</span>
                    <span id="progressPercent">0%</span>
                </div>
                <div class="progress-bar-bg">
                    <div class="progress-bar-fill" id="progressFill"></div>
                </div>
            </div>
        </div>
    </div>

    <script>
    (function() {
        // ================= IndexedDB =================
        const DB_NAME = 'APKHubDB';
        const STORE = 'apkFiles';
        const DB_VERSION = 1;
        let dbPromise = null;

        function openDB() {
            if (dbPromise) return dbPromise;
            dbPromise = new Promise((resolve, reject) => {
                const req = indexedDB.open(DB_NAME, DB_VERSION);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(STORE)) {
                        const store = db.createObjectStore(STORE, { keyPath: 'id', autoIncrement: true });
                        store.createIndex('name', 'name', { unique: false });
                    }
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
            return dbPromise;
        }

        async function dbAdd(fileRecord) {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE, 'readwrite');
                const store = tx.objectStore(STORE);
                const req = store.add(fileRecord);
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        async function dbGetAll() {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE, 'readonly');
                const store = tx.objectStore(STORE);
                const req = store.getAll();
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        async function dbGet(id) {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE, 'readonly');
                const store = tx.objectStore(STORE);
                const req = store.get(id);
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        async function dbDelete(id) {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE, 'readwrite');
                const store = tx.objectStore(STORE);
                const req = store.delete(id);
                req.onsuccess = () => resolve();
                req.onerror = () => reject(req.error);
            });
        }

        async function dbClear() {
            const db = await openDB();
            return new Promise((resolve, reject) => {
                const tx = db.transaction(STORE, 'readwrite');
                const store = tx.objectStore(STORE);
                const req = store.clear();
                req.onsuccess = () => resolve();
                req.onerror = () => reject(req.error);
            });
        }

        // ================= DOM =================
        const openUploadBtn = document.getElementById('openUploadBtn');
        const modalOverlay = document.getElementById('modalOverlay');
        const closeModalBtn = document.getElementById('closeModalBtn');
        const dropZone = document.getElementById('dropZone');
        const fileInput = document.getElementById('fileInput');
        const browseBtn = document.getElementById('browseBtn');
        const filesGrid = document.getElementById('filesGrid');
        const fileCount = document.getElementById('fileCount');
        const clearAllBtn = document.getElementById('clearAllBtn');
        const progressContainer = document.getElementById('progressContainer');
        const progressFileName = document.getElementById('progressFileName');
        const progressPercent = document.getElementById('progressPercent');
        const progressFill = document.getElementById('progressFill');

        let currentFiles = [];

        // ================= Утилиты =================
        function formatFileSize(bytes) {
            if (bytes === 0) return '0 Б';
            const k = 1024;
            const sizes = ['Б', 'КБ', 'МБ', 'ГБ'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(1)) + ' ' + sizes[i];
        }

        function formatDate(ts) {
            const d = new Date(ts);
            return d.toLocaleDateString('ru-RU', { day: '2-digit', month: 'short' }) +
                   ' ' + d.toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' });
        }

        function isApkFile(file) {
            return file.name.toLowerCase().endsWith('.apk');
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // ================= Модальное окно =================
        function openModal() {
            modalOverlay.classList.add('active');
            progressContainer.style.display = 'none';
            progressFill.style.width = '0%';
            progressPercent.textContent = '0%';
            fileInput.value = '';
        }
        function closeModal() {
            modalOverlay.classList.remove('active');
            dropZone.classList.remove('drag-over');
        }

        openUploadBtn.addEventListener('click', openModal);
        closeModalBtn.addEventListener('click', closeModal);
        modalOverlay.addEventListener('click', (e) => {
            if (e.target === modalOverlay) closeModal();
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && modalOverlay.classList.contains('active')) closeModal();
        });

        // ================= Рендер =================
        async function renderFiles() {
            currentFiles = await dbGetAll();
            fileCount.textContent = currentFiles.length;

            if (currentFiles.length === 0) {
                filesGrid.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-inbox"></i>
                        <h3>Пока нет загруженных APK</h3>
                        <p>Нажмите кнопку «Загрузить APK» в верхнем углу, чтобы добавить первый файл</p>
                        <button class="upload-btn" id="emptyUploadBtn">
                            <i class="fas fa-cloud-upload-alt"></i> Загрузить APK
                        </button>
                    </div>
                `;
                const emptyBtn = document.getElementById('emptyUploadBtn');
                if (emptyBtn) emptyBtn.addEventListener('click', openModal);
                return;
            }

            filesGrid.innerHTML = '';
            currentFiles.forEach((f) => {
                const card = document.createElement('div');
                card.className = 'file-card';
                card.innerHTML = `
                    <div class="file-card-header">
                        <div class="file-apk-icon"><i class="fab fa-android"></i></div>
                        <button class="file-remove" data-id="${f.id}" aria-label="Удалить файл">
                            <i class="fas fa-times"></i>
                        </button>
                    </div>
                    <span class="file-badge"><i class="fas fa-check-circle"></i> готов</span>
                    <div class="file-name" title="${escapeHtml(f.name)}">${escapeHtml(f.name)}</div>
                    <div class="file-meta">
                        <div class="file-meta-item"><i class="fas fa-hdd"></i> ${formatFileSize(f.size)}</div>
                        <div class="file-meta-item"><i class="fas fa-calendar-alt"></i> ${formatDate(f.uploadedAt)}</div>
                    </div>
                    <button class="download-btn" data-id="${f.id}">
                        <i class="fas fa-download"></i> Скачать
                    </button>
                `;
                filesGrid.appendChild(card);
            });

            // Кнопки удаления
            document.querySelectorAll('.file-remove').forEach(btn => {
                btn.addEventListener('click', async (e) => {
                    e.stopPropagation();
                    const id = Number(btn.dataset.id);
                    await dbDelete(id);
                    renderFiles();
                });
            });

            // Кнопки скачивания
            document.querySelectorAll('.download-btn').forEach(btn => {
                btn.addEventListener('click', async (e) => {
                    e.stopPropagation();
                    const id = Number(btn.dataset.id);
                    btn.disabled = true;
                    const original = btn.innerHTML;
                    btn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Подготовка...';
                    try {
                        await downloadFile(id);
                    } catch (err) {
                        alert('Не удалось скачать файл: ' + err.message);
                    } finally {
                        btn.disabled = false;
                        btn.innerHTML = original;
                    }
                });
            });
        }

        // ================= Скачивание =================
        async function downloadFile(id) {
            const record = await dbGet(id);
            if (!record) throw new Error('Файл не найден в хранилище');

            const blob = record.blob;
            const url = URL.createObjectURL(blob);

            const a = document.createElement('a');
            a.href = url;
            a.download = record.name || 'file.apk';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            setTimeout(() => URL.revokeObjectURL(url), 5000);
        }

        // ================= Загрузка =================
        function simulateUpload(file) {
            progressContainer.style.display = 'block';
            progressFileName.textContent = file.name;
            progressFileName.title = file.name;
            progressPercent.textContent = '0%';
            progressFill.style.width = '0%';

            let progress = 0;
            const totalTime = 1200;
            const intervalTime = 40;
            const step = 100 / (totalTime / intervalTime);

            return new Promise((resolve) => {
                const interval = setInterval(() => {
                    progress += step;
                    if (progress >= 100) {
                        progress = 100;
                        clearInterval(interval);
                        progressPercent.textContent = '100%';
                        progressFill.style.width = '100%';
                        setTimeout(resolve, 200);
                    } else {
                        progressPercent.textContent = Math.floor(progress) + '%';
                        progressFill.style.width = progress + '%';
                    }
                }, intervalTime);
            });
        }

        async function handleFiles(files) {
            if (!files || files.length === 0) return;
            const file = files[0];

            if (!isApkFile(file)) {
                alert('Пожалуйста, выберите файл с расширением .apk');
                fileInput.value = '';
                return;
            }

            const MAX_SIZE = 1024 * 1024 * 1024;
            if (file.size > MAX_SIZE) {
                alert('Файл слишком большой (макс. 1 ГБ)');
                fileInput.value = '';
                return;
            }

            // 1) Имитация загрузки с прогрессом
            await simulateUpload(file);

            // 2) Сохраняем в IndexedDB
            try {
                await dbAdd({
                    name: file.name,
                    size: file.size,
                    type: file.type || 'application/vnd.android.package-archive',
                    uploadedAt: Date.now(),
                    blob: file,
                });
            } catch (err) {
                alert('Ошибка сохранения файла: ' + err.message);
            }

            // 3) Скрываем прогресс, закрываем модалку, обновляем список
            progressContainer.style.display = 'none';
            progressFill.style.width = '0%';
            progressPercent.textContent = '0%';
            fileInput.value = '';
            closeModal();
            renderFiles();
        }

        // ================= События зоны загрузки =================
        dropZone.addEventListener('click', (e) => {
            if (e.target.closest('.browse-btn')) {
                fileInput.click();
                return;
            }
            fileInput.click();
        });
        browseBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            fileInput.click();
        });
        fileInput.addEventListener('change', () => {
            if (fileInput.files.length > 0) handleFiles(fileInput.files);
        });

        dropZone.addEventListener('dragover', (e) => {
            e.preventDefault(); e.stopPropagation();
            dropZone.classList.add('drag-over');
        });
        dropZone.addEventListener('dragleave', (e) => {
            e.preventDefault(); e.stopPropagation();
            dropZone.classList.remove('drag-over');
        });
        dropZone.addEventListener('drop', (e) => {
            e.preventDefault(); e.stopPropagation();
            dropZone.classList.remove('drag-over');
            if (e.dataTransfer.files.length > 0) handleFiles(e.dataTransfer.files);
        });

        window.addEventListener('dragover', (e) => e.preventDefault());
        window.addEventListener('drop', (e) => e.preventDefault());

        // ================= Очистка =================
        clearAllBtn.addEventListener('click', async () => {
            if (currentFiles.length === 0) return;
            if (confirm('Удалить все загруженные APK?')) {
                await dbClear();
                renderFiles();
            }
        });

        // ================= Старт =================
        renderFiles().catch(err => {
            console.error(err);
            filesGrid.innerHTML = `<div class="empty-state">
                <i class="fas fa-exclamation-triangle" style="color:#f87171"></i>
                <h3>Не удалось открыть хранилище</h3>
                <p>${escapeHtml(err.message)}</p>
            </div>`;
        });
    })();
    </script>
</body>
</html>
