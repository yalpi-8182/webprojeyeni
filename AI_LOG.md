YAPAY ZEKAYA SORDUĞUM:
bir web sitesi yapıcam . siteye üye olmak için 2 seçenek var: kullanıcı ve dükkan sahibi. dükkan sahibi olarak kayıt yapılırsa dükkandaki kitapları,stokları ve fiyatları siteye yükleyenebilecek.eğer kullanıcı olarak kayıt yapılırsa dükkanların paylaştığı bilgileri görebilecek.yani sitemiz kitap ararken dükkan dükkan gezmek yerine siteden bakıp hangi dükkanda hangi kitap var öğrenmemize yarayacak.bunun için html,style ve script içeren kodları yaz.geri kalan detayları da nasıl olması gerekiyorsa hallet.sadece kodları ver ben direkt kopyala yapıştır yapıcam.

VERDİĞİ CEVAP:
Aşağıdaki kodu tek bir .html dosyasına (örneğin index.html) yapıştırıp tarayıcıda doğrudan çalıştırabilirsin:

HTML
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --secondary: #f59e0b;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --success: #10b981;
            --danger: #ef4444;
            --radius: 12px;
            --shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.08);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--card-bg);
            border-bottom: 1px solid var(--border);
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 1px 3px rgba(0,0,0,0.03);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 800;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo span {
            color: var(--secondary);
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .role-badge {
            font-size: 0.8rem;
            font-weight: 600;
            padding: 0.3rem 0.75rem;
            border-radius: 999px;
            background: #eff6ff;
            color: var(--primary);
        }

        .role-badge.owner {
            background: #fef3c7;
            color: #b45309;
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 460px;
            margin: 2rem auto;
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-tabs {
            display: flex;
            border-bottom: 1px solid var(--border);
            background: #f1f5f9;
        }

        .auth-tab {
            flex: 1;
            padding: 1rem;
            text-align: center;
            font-weight: 600;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            background: transparent;
            transition: all 0.2s;
        }

        .auth-tab.active {
            background: var(--card-bg);
            color: var(--primary);
            border-bottom: 2px solid var(--primary);
        }

        .auth-body {
            padding: 1.75rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.875rem;
            font-weight: 600;
            margin-bottom: 0.4rem;
            color: var(--text-main);
        }

        .form-control {
            width: 100%;
            padding: 0.7rem 0.9rem;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 0.95rem;
            transition: border-color 0.2s;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.15rem;
        }

        .role-option {
            border: 2px solid var(--border);
            border-radius: 10px;
            padding: 0.85rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
            user-select: none;
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--primary);
            background: #eff6ff;
            color: var(--primary);
        }

        .role-option strong {
            display: block;
            font-size: 0.95rem;
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.4rem;
            padding: 0.75rem 1.25rem;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            border: none;
            transition: all 0.2s;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            width: 100%;
        }

        .btn-primary:hover {
            background: var(--primary-hover);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.5rem 0.9rem;
            font-size: 0.85rem;
        }

        .btn-outline:hover {
            background: #f1f5f9;
        }

        .btn-danger {
            background: #fee2e2;
            color: var(--danger);
            padding: 0.4rem 0.75rem;
            font-size: 0.8rem;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: white;
        }

        .demo-box {
            margin-top: 1.25rem;
            padding-top: 1.1rem;
            border-top: 1px dashed var(--border);
            text-align: center;
        }

        .demo-box p {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 0.6rem;
        }

        .demo-buttons {
            display: flex;
            gap: 0.5rem;
        }

        .demo-buttons button {
            flex: 1;
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 1.25rem 1.5rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
        }

        .stat-card span {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 500;
        }

        .stat-card h3 {
            font-size: 1.75rem;
            margin-top: 0.35rem;
            color: var(--text-main);
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 350px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            padding: 1.5rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            margin-bottom: 1.25rem;
            padding-bottom: 0.75rem;
            border-bottom: 1px solid var(--border);
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.9rem 0.75rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.92rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 600;
            background: #f8fafc;
        }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: #f1f5f9;
            padding: 0.2rem 0.4rem;
            border-radius: 6px;
        }

        .stock-btn {
            border: none;
            background: white;
            width: 24px;
            height: 24px;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 1px 2px rgba(0,0,0,0.06);
        }

        .stock-btn:hover {
            background: var(--primary);
            color: white;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--card-bg);
            padding: 1.25rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: 1fr 200px 200px auto;
            gap: 1rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        @media (max-width: 850px) {
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
            gap: 1.25rem;
        }

        .book-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 1.35rem;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.15s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 0.5rem;
            margin-bottom: 0.5rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 0.25rem 0.6rem;
            border-radius: 6px;
            background: #f1f5f9;
            color: var(--text-muted);
        }

        .stock-badge {
            font-size: 0.78rem;
            font-weight: 600;
            padding: 0.25rem 0.65rem;
            border-radius: 999px;
        }

        .stock-in {
            background: #d1fae5;
            color: #065f46;
        }

        .stock-out {
            background: #fee2e2;
            color: #991b1b;
        }

        .book-title {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 1rem;
        }

        .shop-info {
            background: #f8fafc;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.85rem;
            margin-bottom: 1rem;
            font-size: 0.85rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.25rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.15rem;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.75rem;
            border-top: 1px solid var(--border);
        }

        .price-tag {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--primary);
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem;
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .alert {
            padding: 0.75rem 1rem;
            border-radius: 8px;
            font-size: 0.88rem;
            margin-bottom: 1rem;
            font-weight: 500;
        }

        .alert-error {
            background: #fee2e2;
            color: #991b1b;
        }

        .alert-success {
            background: #d1fae5;
            color: #065f46;
        }
    </style>
</head>
<body>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            📚 Kitap<span>Bul</span>
        </div>
        <div id="userBar" class="user-bar hidden">
            <span id="welcomeText" style="font-weight: 600; font-size: 0.92rem;"></span>
            <span id="roleBadge" class="role-badge"></span>
            <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
            <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>

                    <div class="demo-box">
                        <p>Hızlı Test İçin Tek Tıkla Demo Girişi:</p>
                        <div class="demo-buttons">
                            <button type="button" class="btn btn-outline" onclick="quickLogin('user')">👤 Kullanıcı Girişi</button>
                            <button type="button" class="btn btn-outline" onclick="quickLogin('owner')">🏪 Dükkan Girişi</button>
                        </div>
                    </div>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                </select>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                </select>

                <label style="display:flex; align-items:center; gap:0.45rem; font-size:0.88rem; font-weight:600; cursor:pointer; white-space:nowrap;">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()" style="width:16px; height:16px;">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>
    </main>

    <script>
        // Varsayılan Başlangıç Verileri (İlk açılışta localStorage boşsa yüklenir)
        const DEFAULT_USERS = [
            {
                id: 'u1',
                name: 'Ahmet Yılmaz',
                email: 'kullanici@demo.com',
                password: '1234',
                role: 'user'
            },
            {
                id: 's1',
                name: 'Mehmet Kaya',
                email: 'dukkan@demo.com',
                password: '1234',
                role: 'owner',
                shopName: 'Kاردelen Kitap & Kırtasiye',
                shopAddress: 'Terme Cad. No: 24 Merkez | Tel: 0386 213 00 11'
            },
            {
                id: 's2',
                name: 'Zeynep Demir',
                email: 'zeynep@demo.com',
                password: '1234',
                role: 'owner',
                shopName: 'Ahi Sahaf & Kitabevi',
                shopAddress: 'Ankara Cad. Kültür Pasajı No: 8 | Tel: 0386 214 55 44'
            }
        ];

        const DEFAULT_BOOKS = [
            {
                id: 'b1',
                ownerId: 's1',
                shopName: 'Kardelen Kitap & Kırtasiye',
                shopAddress: 'Terme Cad. No: 24 Merkez | Tel: 0386 213 00 11',
                title: 'Olasılıksız',
                author: 'Adam Fawer',
                category: 'Bilim Kurgu',
                stock: 7,
                price: 215,
                shelf: 'B-2 Rafı'
            },
            {
                id: 'b2',
                ownerId: 's2',
                shopName: 'Ahi Sahaf & Kitabevi',
                shopAddress: 'Ankara Cad. Kültür Pasajı No: 8 | Tel: 0386 214 55 44',
                title: 'Olasılıksız',
                author: 'Adam Fawer',
                category: 'Bilim Kurgu',
                stock: 2,
                price: 190,
                shelf: 'Giriş Sol Reyon'
            },
            {
                id: 'b3',
                ownerId: 's1',
                shopName: 'Kardelen Kitap & Kırtasiye',
                shopAddress: 'Terme Cad. No: 24 Merkez | Tel: 0386 213 00 11',
                title: 'Yeni Hayat',
                author: 'Orhan Pamuk',
                category: 'Roman',
                stock: 4,
                price: 165,
                shelf: 'A-1 Rafı'
            },
            {
                id: 'b4',
                ownerId: 's2',
                shopName: 'Ahi Sahaf & Kitabevi',
                shopAddress: 'Ankara Cad. Kültür Pasajı No: 8 | Tel: 0386 214 55 44',
                title: 'Kürk Mantolu Madonna',
                author: 'Sabahattin Ali',
                category: 'Roman',
                stock: 12,
                price: 85,
                shelf: 'C-4 Rafı'
            },
            {
                id: 'b5',
                ownerId: 's2',
                shopName: 'Ahi Sahaf & Kitabevi',
                shopAddress: 'Ankara Cad. Kültür Pasajı No: 8 | Tel: 0386 214 55 44',
                title: 'Süpermen Türk Olsaydı',
                author: 'Ahmet Şerif İzgören',
                category: 'Kişisel Gelişim',
                stock: 0,
                price: 140,
                shelf: 'D-1 Rafı'
            }
        ];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;

        // Uygulama Başlatma
        function initApp() {
            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            saveData();

            if (storedSession) {
                currentUser = JSON.parse(storedSession);
                routeUser();
            }
        }

        function saveData() {
            localStorage.setItem('kb_users', JSON.stringify(users));
            localStorage.setItem('kb_books', JSON.stringify(books));
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            currentUser = found;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Tek Tıkla Demo Girişi
        function quickLogin(role) {
            const targetEmail = role === 'owner' ? 'dukkan@demo.com' : 'kullanici@demo.com';
            const found = users.find(u => u.email === targetEmail);
            if (found) {
                currentUser = found;
                localStorage.setItem('kb_session', JSON.stringify(currentUser));
                routeUser();
            }
        }

        // Çıkış İşlemi
        function logout() {
            currentUser = null;
            ownerViewingSearch = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';

            const newBook = {
                id: 'b_' + Date.now(),
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:#64748b;">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong style="display:block; color:#0f172a;">${escapeHtml(book.title)}</strong>
                        <span style="font-size:0.82rem; color:#64748b;">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div style="font-size:0.78rem; color:#64748b; margin-top:4px;">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span style="min-width:26px; text-align:center; font-weight:700; color:${book.stock > 0 ? '#065f46' : '#991b1b'};">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:95px; padding:0.35rem 0.5rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesStock;
            });

            if (sort === 'priceAsc') filtered.sort((a, b) => a.price - b.price);
            if (sort === 'priceDesc') filtered.sort((a, b) => b.price - a.price);
            if (sort === 'stockDesc') filtered.sort((a, b) => b.stock - a.stock);

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                        </div>
                    </div>

                    <div class="book-footer">
                        <span style="font-size:0.82rem; color:#64748b; font-weight:600;">Dükkan Satış Fiyatı</span>
                        <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                    </div>
                </div>
            `).join('');
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>
İstersen bu yapıya kullanıcılar için kitap ayırtma (rezervasyon) veya dükkan konumunu haritada gösterme özelliği de ekleyebilirim; hangisini dahil edelim?

BEN NE YAPTIM:
yapay  zeka siteye test modu da eklemişti. ben de test moduyla ilgili kodları kaldırdım. kalan kodları olduğu gibi yapıştırdım.







YAPAY ZEKAYA SORDUĞUM:siteye dergi, bilişim ,bilim ,cografya kategorisi için farama filtresi ekle.diğer filtreler aynı kalsın geri kalan şeylere dokunma 

BANA SÖYLEDİĞİ: Dergi, Bilişim, Bilim ve Coğrafya kategorileri hem arama filtresine (#categoryFilter) hem de dükkan sahiplerinin bu kategorilerde ürün ekleyebilmesi için kitap ekleme menüsüne (#bookCategory) eklendi; diğer tüm kısımlar olduğu gibi bırakıldı:

HTML
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --secondary: #f59e0b;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --success: #10b981;
            --danger: #ef4444;
            --radius: 12px;
            --shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.08);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--card-bg);
            border-bottom: 1px solid var(--border);
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 1px 3px rgba(0,0,0,0.03);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 800;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo span {
            color: var(--secondary);
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .role-badge {
            font-size: 0.8rem;
            font-weight: 600;
            padding: 0.3rem 0.75rem;
            border-radius: 999px;
            background: #eff6ff;
            color: var(--primary);
        }

        .role-badge.owner {
            background: #fef3c7;
            color: #b45309;
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 460px;
            margin: 2rem auto;
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-tabs {
            display: flex;
            border-bottom: 1px solid var(--border);
            background: #f1f5f9;
        }

        .auth-tab {
            flex: 1;
            padding: 1rem;
            text-align: center;
            font-weight: 600;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            background: transparent;
            transition: all 0.2s;
        }

        .auth-tab.active {
            background: var(--card-bg);
            color: var(--primary);
            border-bottom: 2px solid var(--primary);
        }

        .auth-body {
            padding: 1.75rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.875rem;
            font-weight: 600;
            margin-bottom: 0.4rem;
            color: var(--text-main);
        }

        .form-control {
            width: 100%;
            padding: 0.7rem 0.9rem;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 0.95rem;
            transition: border-color 0.2s;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.15rem;
        }

        .role-option {
            border: 2px solid var(--border);
            border-radius: 10px;
            padding: 0.85rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
            user-select: none;
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--primary);
            background: #eff6ff;
            color: var(--primary);
        }

        .role-option strong {
            display: block;
            font-size: 0.95rem;
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.4rem;
            padding: 0.75rem 1.25rem;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            border: none;
            transition: all 0.2s;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            width: 100%;
        }

        .btn-primary:hover {
            background: var(--primary-hover);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.5rem 0.9rem;
            font-size: 0.85rem;
        }

        .btn-outline:hover {
            background: #f1f5f9;
        }

        .btn-danger {
            background: #fee2e2;
            color: var(--danger);
            padding: 0.4rem 0.75rem;
            font-size: 0.8rem;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: white;
        }

        .demo-box {
            margin-top: 1.25rem;
            padding-top: 1.1rem;
            border-top: 1px dashed var(--border);
            text-align: center;
        }

        .demo-box p {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 0.6rem;
        }

        .demo-buttons {
            display: flex;
            gap: 0.5rem;
        }

        .demo-buttons button {
            flex: 1;
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 1.25rem 1.5rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
        }

        .stat-card span {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 500;
        }

        .stat-card h3 {
            font-size: 1.75rem;
            margin-top: 0.35rem;
            color: var(--text-main);
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 350px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            padding: 1.5rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            margin-bottom: 1.25rem;
            padding-bottom: 0.75rem;
            border-bottom: 1px solid var(--border);
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.9rem 0.75rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.92rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 600;
            background: #f8fafc;
        }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: #f1f5f9;
            padding: 0.2rem 0.4rem;
            border-radius: 6px;
        }

        .stock-btn {
            border: none;
            background: white;
            width: 24px;
            height: 24px;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 1px 2px rgba(0,0,0,0.06);
        }

        .stock-btn:hover {
            background: var(--primary);
            color: white;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--card-bg);
            padding: 1.25rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: 1fr 200px 200px auto;
            gap: 1rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        @media (max-width: 850px) {
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
            gap: 1.25rem;
        }

        .book-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 1.35rem;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.15s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 0.5rem;
            margin-bottom: 0.5rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 0.25rem 0.6rem;
            border-radius: 6px;
            background: #f1f5f9;
            color: var(--text-muted);
        }

        .stock-badge {
            font-size: 0.78rem;
            font-weight: 600;
            padding: 0.25rem 0.65rem;
            border-radius: 999px;
        }

        .stock-in {
            background: #d1fae5;
            color: #065f46;
        }

        .stock-out {
            background: #fee2e2;
            color: #991b1b;
        }

        .book-title {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 1rem;
        }

        .shop-info {
            background: #f8fafc;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.85rem;
            margin-bottom: 1rem;
            font-size: 0.85rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.25rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.15rem;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.75rem;
            border-top: 1px solid var(--border);
        }

        .price-tag {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--primary);
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem;
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .alert {
            padding: 0.75rem 1rem;
            border-radius: 8px;
            font-size: 0.88rem;
            margin-bottom: 1rem;
            font-weight: 500;
        }

        .alert-error {
            background: #fee2e2;
            color: #991b1b;
        }

        .alert-success {
            background: #d1fae5;
            color: #065f46;
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.5rem;
            margin-top: 0.85rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.55rem 0.75rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: #ffffff;
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-fav:hover {
            background: #fef2f2;
            border-color: #fecaca;
            color: var(--danger);
        }

        .btn-fav.active {
            background: #fee2e2;
            border-color: #fca5a5;
            color: #b91c1c;
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.55rem 0.75rem;
            border-radius: 8px;
            border: none;
            background: var(--primary);
            color: white;
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-cart:hover:not(:disabled) {
            background: var(--primary-hover);
        }

        .btn-cart:disabled {
            background: #cbd5e1;
            color: #64748b;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--primary);
            color: white;
            font-size: 0.72rem;
            font-weight: 700;
            padding: 0.1rem 0.45rem;
            border-radius: 999px;
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            border-bottom: 1px solid var(--border);
            padding-bottom: 0.75rem;
        }

        .profile-tab-btn {
            padding: 0.55rem 1rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: #f8fafc;
            color: var(--text-muted);
            font-weight: 600;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s;
        }

        .profile-tab-btn.active {
            background: var(--primary);
            border-color: var(--primary);
            color: white;
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1rem;
            border: 1px solid var(--border);
            border-radius: 10px;
            margin-bottom: 0.85rem;
            background: #f8fafc;
            flex-wrap: wrap;
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.15rem;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1rem;
            border-top: 2px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }
    </style>
</head>
<body>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            📚 Kitap<span>Bul</span>
        </div>
        <div id="userBar" class="user-bar hidden">
            <span id="welcomeText" style="font-weight: 600; font-size: 0.92rem;"></span>
            <span id="roleBadge" class="role-badge"></span>
            <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
            <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
            </button>
            <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                </select>

                <label style="display:flex; align-items:center; gap:0.45rem; font-size:0.88rem; font-weight:600; cursor:pointer; white-space:nowrap;">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()" style="width:16px; height:16px;">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 style="font-size:1.45rem;">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled style="background:#f1f5f9; color:#64748b;">
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <script>
        // Varsayılan Başlangıç Verileri (İlk açılışta localStorage boşsa yüklenir)
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';

        // Uygulama Başlatma
        function initApp() {
            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            saveData();

            if (storedSession) {
                currentUser = JSON.parse(storedSession);
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            saveData();
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            updateNavCartBadge();
        }

        function saveData() {
            localStorage.setItem('kb_users', JSON.stringify(users));
            localStorage.setItem('kb_books', JSON.stringify(books));
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';

            const newBook = {
                id: 'b_' + Date.now(),
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:#64748b;">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong style="display:block; color:#0f172a;">${escapeHtml(book.title)}</strong>
                        <span style="font-size:0.82rem; color:#64748b;">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div style="font-size:0.78rem; color:#64748b; margin-top:4px;">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span style="min-width:26px; text-align:center; font-weight:700; color:${book.stock > 0 ? '#065f46' : '#991b1b'};">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:95px; padding:0.35rem 0.5rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesStock;
            });

            if (sort === 'priceAsc') filtered.sort((a, b) => a.price - b.price);
            if (sort === 'priceDesc') filtered.sort((a, b) => b.price - a.price);
            if (sort === 'stockDesc') filtered.sort((a, b) => b.stock - a.stock);

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span style="font-size:0.82rem; color:#64748b; font-weight:600;">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                book.stock = Math.max(0, book.stock - item.qty);
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span style="color:var(--primary); font-weight:700;">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.5rem;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-primary" style="width:auto;" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span style="color:var(--primary); font-weight:700;">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>
Arama çubuğuna fiyat aralığı veya dükkan bazlı filtreleme de eklememi ister misin?

BEN NE YAPTIM:HEPSİNİ

YAPAY ZEKAYA SORDUĞUM:KitapBul koduna mevcut yapıya dokunmadan minimum-maksimum fiyat aralığı ve dükkan seçimi filtresi ekle.

VERDİĞİ CEVAP: Mevcut yapıya dokunmadan arama çubuğuna dükkan seçimi (#shopFilter) ve minimum–maksimum fiyat aralığı (#minPriceFilter / #maxPriceFilter) filtreleri eklendi. Dükkan listesi, sistemdeki dükkan sahiplerinden ve kayıtlı kitaplardan otomatik olarak doldurulur.

<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --secondary: #f59e0b;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --success: #10b981;
            --danger: #ef4444;
            --radius: 12px;
            --shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.08);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--card-bg);
            border-bottom: 1px solid var(--border);
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 1px 3px rgba(0,0,0,0.03);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 800;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo span {
            color: var(--secondary);
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .role-badge {
            font-size: 0.8rem;
            font-weight: 600;
            padding: 0.3rem 0.75rem;
            border-radius: 999px;
            background: #eff6ff;
            color: var(--primary);
        }

        .role-badge.owner {
            background: #fef3c7;
            color: #b45309;
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 460px;
            margin: 2rem auto;
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-tabs {
            display: flex;
            border-bottom: 1px solid var(--border);
            background: #f1f5f9;
        }

        .auth-tab {
            flex: 1;
            padding: 1rem;
            text-align: center;
            font-weight: 600;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            background: transparent;
            transition: all 0.2s;
        }

        .auth-tab.active {
            background: var(--card-bg);
            color: var(--primary);
            border-bottom: 2px solid var(--primary);
        }

        .auth-body {
            padding: 1.75rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.875rem;
            font-weight: 600;
            margin-bottom: 0.4rem;
            color: var(--text-main);
        }

        .form-control {
            width: 100%;
            padding: 0.7rem 0.9rem;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 0.95rem;
            transition: border-color 0.2s;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.15rem;
        }

        .role-option {
            border: 2px solid var(--border);
            border-radius: 10px;
            padding: 0.85rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
            user-select: none;
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--primary);
            background: #eff6ff;
            color: var(--primary);
        }

        .role-option strong {
            display: block;
            font-size: 0.95rem;
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.4rem;
            padding: 0.75rem 1.25rem;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            border: none;
            transition: all 0.2s;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            width: 100%;
        }

        .btn-primary:hover {
            background: var(--primary-hover);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.5rem 0.9rem;
            font-size: 0.85rem;
        }

        .btn-outline:hover {
            background: #f1f5f9;
        }

        .btn-danger {
            background: #fee2e2;
            color: var(--danger);
            padding: 0.4rem 0.75rem;
            font-size: 0.8rem;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: white;
        }

        .demo-box {
            margin-top: 1.25rem;
            padding-top: 1.1rem;
            border-top: 1px dashed var(--border);
            text-align: center;
        }

        .demo-box p {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 0.6rem;
        }

        .demo-buttons {
            display: flex;
            gap: 0.5rem;
        }

        .demo-buttons button {
            flex: 1;
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 1.25rem 1.5rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
        }

        .stat-card span {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 500;
        }

        .stat-card h3 {
            font-size: 1.75rem;
            margin-top: 0.35rem;
            color: var(--text-main);
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 350px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            padding: 1.5rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            margin-bottom: 1.25rem;
            padding-bottom: 0.75rem;
            border-bottom: 1px solid var(--border);
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.9rem 0.75rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.92rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 600;
            background: #f8fafc;
        }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: #f1f5f9;
            padding: 0.2rem 0.4rem;
            border-radius: 6px;
        }

        .stock-btn {
            border: none;
            background: white;
            width: 24px;
            height: 24px;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 1px 2px rgba(0,0,0,0.06);
        }

        .stock-btn:hover {
            background: var(--primary);
            color: white;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--card-bg);
            padding: 1.25rem;
            border-radius: var(--radius);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 0.85rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        .search-bar #searchInput {
            grid-column: 1 / -1;
        }

        .price-range-group {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .price-range-group input {
            min-width: 0;
        }

        @media (max-width: 850px) {
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
            gap: 1.25rem;
        }

        .book-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 1.35rem;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.15s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 0.5rem;
            margin-bottom: 0.5rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 0.25rem 0.6rem;
            border-radius: 6px;
            background: #f1f5f9;
            color: var(--text-muted);
        }

        .stock-badge {
            font-size: 0.78rem;
            font-weight: 600;
            padding: 0.25rem 0.65rem;
            border-radius: 999px;
        }

        .stock-in {
            background: #d1fae5;
            color: #065f46;
        }

        .stock-out {
            background: #fee2e2;
            color: #991b1b;
        }

        .book-title {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 1rem;
        }

        .shop-info {
            background: #f8fafc;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.85rem;
            margin-bottom: 1rem;
            font-size: 0.85rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.25rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.15rem;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.75rem;
            border-top: 1px solid var(--border);
        }

        .price-tag {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--primary);
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem;
            background: var(--card-bg);
            border-radius: var(--radius);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .alert {
            padding: 0.75rem 1rem;
            border-radius: 8px;
            font-size: 0.88rem;
            margin-bottom: 1rem;
            font-weight: 500;
        }

        .alert-error {
            background: #fee2e2;
            color: #991b1b;
        }

        .alert-success {
            background: #d1fae5;
            color: #065f46;
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.5rem;
            margin-top: 0.85rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.55rem 0.75rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: #ffffff;
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-fav:hover {
            background: #fef2f2;
            border-color: #fecaca;
            color: var(--danger);
        }

        .btn-fav.active {
            background: #fee2e2;
            border-color: #fca5a5;
            color: #b91c1c;
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.55rem 0.75rem;
            border-radius: 8px;
            border: none;
            background: var(--primary);
            color: white;
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-cart:hover:not(:disabled) {
            background: var(--primary-hover);
        }

        .btn-cart:disabled {
            background: #cbd5e1;
            color: #64748b;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--primary);
            color: white;
            font-size: 0.72rem;
            font-weight: 700;
            padding: 0.1rem 0.45rem;
            border-radius: 999px;
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            border-bottom: 1px solid var(--border);
            padding-bottom: 0.75rem;
        }

        .profile-tab-btn {
            padding: 0.55rem 1rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: #f8fafc;
            color: var(--text-muted);
            font-weight: 600;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s;
        }

        .profile-tab-btn.active {
            background: var(--primary);
            border-color: var(--primary);
            color: white;
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1rem;
            border: 1px solid var(--border);
            border-radius: 10px;
            margin-bottom: 0.85rem;
            background: #f8fafc;
            flex-wrap: wrap;
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.15rem;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1rem;
            border-top: 2px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }
    </style>
</head>
<body>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            📚 Kitap<span>Bul</span>
        </div>
        <div id="userBar" class="user-bar hidden">
            <span id="welcomeText" style="font-weight: 600; font-size: 0.92rem;"></span>
            <span id="roleBadge" class="role-badge"></span>
            <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
            <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
            </button>
            <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="shopFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Dükkanlar</option>
                </select>

                <div class="price-range-group">
                    <input type="number" id="minPriceFilter" class="form-control" min="0" step="1" placeholder="Min ₺" oninput="renderUserBooks()">
                    <span style="color:var(--text-muted); font-weight:600;">-</span>
                    <input type="number" id="maxPriceFilter" class="form-control" min="0" step="1" placeholder="Max ₺" oninput="renderUserBooks()">
                </div>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                </select>

                <label style="display:flex; align-items:center; gap:0.45rem; font-size:0.88rem; font-weight:600; cursor:pointer; white-space:nowrap;">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()" style="width:16px; height:16px;">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 style="font-size:1.45rem;">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled style="background:#f1f5f9; color:#64748b;">
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <script>
        // Varsayılan Başlangıç Verileri (İlk açılışta localStorage boşsa yüklenir)
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';
        let lastShopListSignature = '';

        // Uygulama Başlatma
        function initApp() {
            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            saveData();

            if (storedSession) {
                currentUser = JSON.parse(storedSession);
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            saveData();
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            updateNavCartBadge();
        }

        function saveData() {
            localStorage.setItem('kb_users', JSON.stringify(users));
            localStorage.setItem('kb_books', JSON.stringify(books));
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';

            const newBook = {
                id: 'b_' + Date.now(),
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:#64748b;">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong style="display:block; color:#0f172a;">${escapeHtml(book.title)}</strong>
                        <span style="font-size:0.82rem; color:#64748b;">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div style="font-size:0.78rem; color:#64748b; margin-top:4px;">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span style="min-width:26px; text-align:center; font-weight:700; color:${book.stock > 0 ? '#065f46' : '#991b1b'};">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:95px; padding:0.35rem 0.5rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Dükkan Seçimi Filtresini Güncelle
        function populateShopFilter() {
            const shopSelect = document.getElementById('shopFilter');
            if (!shopSelect) return;

            const shopSet = new Set();
            users.forEach(u => {
                if (u.role === 'owner' && u.shopName) shopSet.add(u.shopName);
            });
            books.forEach(b => {
                if (b.shopName) shopSet.add(b.shopName);
            });

            const sortedShops = Array.from(shopSet).sort((a, b) => a.localeCompare(b, 'tr'));
            const signature = sortedShops.join('|');
            if (signature === lastShopListSignature) return;

            lastShopListSignature = signature;
            const currentVal = shopSelect.value;

            shopSelect.innerHTML = `<option value="all">Tüm Dükkanlar</option>` +
                sortedShops.map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`).join('');

            shopSelect.value = sortedShops.includes(currentVal) ? currentVal : 'all';
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            populateShopFilter();

            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const selectedShop = document.getElementById('shopFilter').value;
            const minPriceVal = document.getElementById('minPriceFilter').value;
            const maxPriceVal = document.getElementById('maxPriceFilter').value;
            const minPrice = minPriceVal !== '' ? parseFloat(minPriceVal) : null;
            const maxPrice = maxPriceVal !== '' ? parseFloat(maxPriceVal) : null;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesShop = selectedShop === 'all' || b.shopName === selectedShop;
                const matchesMinPrice = minPrice === null || isNaN(minPrice) || b.price >= minPrice;
                const matchesMaxPrice = maxPrice === null || isNaN(maxPrice) || b.price <= maxPrice;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesShop && matchesMinPrice && matchesMaxPrice && matchesStock;
            });

            if (sort === 'priceAsc') filtered.sort((a, b) => a.price - b.price);
            if (sort === 'priceDesc') filtered.sort((a, b) => b.price - a.price);
            if (sort === 'stockDesc') filtered.sort((a, b) => b.stock - a.stock);

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span style="font-size:0.82rem; color:#64748b; font-weight:600;">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                book.stock = Math.max(0, book.stock - item.qty);
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span style="color:var(--primary); font-weight:700;">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.5rem;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-primary" style="width:auto;" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span style="color:var(--primary); font-weight:700;">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>

YAPAY ZEKAYA SORDUĞUM:@pta şimdi siteyi Piya Tasarımlarına uygun şekilde özelleştir.geri kalan şeyler aynı kalsın

VERDİĞİ CEVAP: Mevcut tüm işlevler, filtreler, profil, sepet ve dükkan paneli aynen korunarak arayüz Piya Tasarım Ailesi (varsayılan Piya Gece Neon Modu, tek tıkla geçişli Piya Açık Modu, cam dokulu kartlar, ambient ışık küreleri, 3D neon kitap logosu ve Plus Jakarta Sans tipografi) kurallarına göre özelleştirildi:<!DOCTYPE html>
<html lang="tr" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root,
        [data-theme="dark"] {
            color-scheme: dark;
            --bg-main: #140A26;
            --bg-deep: #0B0516;
            --surface-card: rgba(30, 16, 56, 0.74);
            --surface-opaque: #1D1036;
            --surface-inner: rgba(18, 9, 36, 0.68);
            --surface-input: rgba(14, 7, 28, 0.78);
            --surface-header: rgba(20, 10, 38, 0.78);
            --surface-hover: rgba(168, 85, 247, 0.14);

            --border: rgba(186, 130, 255, 0.18);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #F8F5FF;
            --text-secondary: #C6B8E2;
            --text-muted: #8F7EB3;

            --purple-deep: #4A148C;
            --purple: #6A1B9A;
            --purple-bright: #A855F7;
            --pink-deep: #880E4F;
            --pink: #D81B60;
            --pink-vivid: #E91E63;
            --pink-neon: #FF2E93;
            --cyan: #38BDF8;
            --gold-start: #FFB300;
            --gold-end: #F59E0B;
            --gold-text: #1A0B2E;
            --success: #10B981;
            --danger: #F43F5E;

            --grad-primary: linear-gradient(135deg, #6A1B9A 0%, #D81B60 55%, #FF2E93 100%);
            --grad-neon: linear-gradient(95deg, #38BDF8 0%, #A855F7 48%, #FF2E93 100%);
            --grad-banner: linear-gradient(135deg, #4A148C, #880E4F);
            --grad-success: linear-gradient(135deg, #059669 0%, #10B981 55%, #06B6D4 100%);
            --grad-gold: linear-gradient(135deg, #FFB300, #F59E0B);

            --radius-card: 24px;
            --radius-control: 15px;
            --radius-inner: 16px;
            --radius-pill: 999px;

            --shadow-card: 0 20px 50px rgba(7, 2, 18, 0.45);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.42);
            --shadow-btn-hover: 0 14px 34px rgba(255, 46, 147, 0.52);

            --stock-in-bg: rgba(16, 185, 129, 0.16);
            --stock-in-text: #34D399;
            --stock-in-border: rgba(16, 185, 129, 0.35);
            --stock-out-bg: rgba(244, 63, 94, 0.16);
            --stock-out-text: #FDA4AF;
            --stock-out-border: rgba(244, 63, 94, 0.35);

            --alert-err-bg: rgba(244, 63, 94, 0.16);
            --alert-err-text: #FDA4AF;
            --alert-ok-bg: rgba(16, 185, 129, 0.16);
            --alert-ok-text: #6EE7B7;

            --orb-opacity: 0.42;
        }

        [data-theme="light"] {
            color-scheme: light;
            --bg-main: #F9F7FC;
            --bg-deep: #F1ECF9;
            --surface-card: rgba(255, 255, 255, 0.92);
            --surface-opaque: #FFFFFF;
            --surface-inner: #F6F2FC;
            --surface-input: #FFFFFF;
            --surface-header: rgba(255, 255, 255, 0.86);
            --surface-hover: rgba(106, 27, 154, 0.07);

            --border: rgba(106, 27, 154, 0.14);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #1E1035;
            --text-secondary: #534173;
            --text-muted: #7C6A9C;

            --shadow-card: 0 16px 42px rgba(74, 20, 140, 0.09);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.32);
            --shadow-btn-hover: 0 14px 32px rgba(216, 27, 96, 0.44);

            --stock-in-bg: rgba(16, 185, 129, 0.13);
            --stock-in-text: #047857;
            --stock-in-border: rgba(16, 185, 129, 0.28);
            --stock-out-bg: rgba(244, 63, 94, 0.12);
            --stock-out-text: #BE123C;
            --stock-out-border: rgba(244, 63, 94, 0.28);

            --alert-err-bg: rgba(244, 63, 94, 0.12);
            --alert-err-text: #BE123C;
            --alert-ok-bg: rgba(16, 185, 129, 0.13);
            --alert-ok-text: #047857;

            --orb-opacity: 0.18;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
        }

        body {
            background: radial-gradient(circle at top center, var(--bg-main) 0%, var(--bg-deep) 100%);
            background-color: var(--bg-main);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-x: hidden;
            transition: background-color 0.25s ease, color 0.25s ease;
        }

        h1, h2, h3, .logo-text, .book-title {
            letter-spacing: -0.02em;
        }

        /* Piya Ambient Işık Küreleri */
        .ambient-bg {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .ambient-orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(110px);
            opacity: var(--orb-opacity);
            transition: opacity 0.3s ease;
        }

        .orb-purple {
            width: 460px;
            height: 460px;
            background: #6A1B9A;
            top: -140px;
            left: -120px;
        }

        .orb-fuchsia {
            width: 440px;
            height: 440px;
            background: #D81B60;
            bottom: -150px;
            right: -120px;
        }

        .orb-cyan {
            width: 340px;
            height: 340px;
            background: #38BDF8;
            top: 32%;
            right: -110px;
            opacity: calc(var(--orb-opacity) * 0.65);
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--surface-header);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-bottom: 1px solid var(--border);
            padding: 0.9rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            user-select: none;
        }

        .piya-logo-icon {
            width: 42px;
            height: 42px;
            border-radius: 24%;
            background: #140A26;
            border: 1px solid rgba(186, 130, 255, 0.28);
            box-shadow: 0 6px 20px rgba(106, 27, 154, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .logo-text {
            font-size: 1.45rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            flex-wrap: wrap;
        }

        .welcome-name {
            font-weight: 700;
            font-size: 0.92rem;
            color: var(--text-main);
        }

        .role-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.35rem 0.85rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.18);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.32);
        }

        [data-theme="light"] .role-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
        }

        .role-badge.owner {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
            box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
        }

        .theme-toggle {
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.5rem 0.9rem;
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .theme-toggle:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1220px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem 3rem;
            position: relative;
            z-index: 1;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 470px;
            margin: 2rem auto;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-banner {
            background: var(--grad-banner);
            padding: 1.5rem 1.75rem;
            color: #F8F5FF;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .auth-banner h1 {
            font-size: 1.35rem;
            font-weight: 800;
            margin-bottom: 0.25rem;
        }

        .auth-banner p {
            font-size: 0.86rem;
            color: rgba(248, 245, 255, 0.84);
        }

        .auth-tabs {
            display: flex;
            gap: 0.4rem;
            padding: 0.6rem;
            margin: 1.25rem 1.75rem 0;
            background: var(--surface-inner);
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
        }

        .auth-tab {
            flex: 1;
            padding: 0.65rem 1rem;
            text-align: center;
            font-weight: 700;
            font-size: 0.9rem;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            border-radius: var(--radius-pill);
            background: transparent;
            transition: all 0.2s ease;
        }

        .auth-tab.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.35);
        }

        .auth-body {
            padding: 1.5rem 1.75rem 1.85rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 0.45rem;
            color: var(--text-secondary);
        }

        .form-control {
            width: 100%;
            padding: 0.75rem 0.95rem;
            background: var(--surface-input);
            color: var(--text-main);
            border: 1px solid var(--border);
            border-radius: var(--radius-control);
            font-size: 0.93rem;
            transition: border-color 0.2s ease, box-shadow 0.2s ease;
            outline: none;
        }

        .form-control::placeholder {
            color: var(--text-muted);
        }

        .form-control:focus {
            border-color: var(--border-hover);
            box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.18);
        }

        .form-control:disabled {
            opacity: 0.65;
            cursor: not-allowed;
        }

        select.form-control option {
            background-color: var(--surface-opaque);
            color: var(--text-main);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.2rem;
        }

        .role-option {
            border: 1.5px solid var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 0.9rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .role-option:hover {
            border-color: var(--border-hover);
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.14);
            box-shadow: 0 0 0 1px rgba(255, 46, 147, 0.25);
        }

        .role-option strong {
            display: block;
            font-size: 0.93rem;
            color: var(--text-main);
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            padding: 0.78rem 1.25rem;
            border-radius: var(--radius-control);
            font-weight: 700;
            font-size: 0.93rem;
            cursor: pointer;
            border: none;
            transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease;
        }

        .btn-primary {
            background: var(--grad-primary);
            color: #FFFFFF;
            width: 100%;
            box-shadow: var(--shadow-btn);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-outline {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.52rem 0.95rem;
            font-size: 0.84rem;
            border-radius: var(--radius-pill);
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
            background: var(--surface-hover);
            transform: translateY(-2px);
        }

        .btn-danger {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border: 1px solid var(--stock-out-border);
            padding: 0.45rem 0.8rem;
            font-size: 0.8rem;
            border-radius: 12px;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: #FFFFFF;
            border-color: var(--danger);
            transform: translateY(-1px);
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 1.75rem;
        }

        .stat-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem 1.6rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            transition: border-color 0.2s ease, transform 0.2s ease;
        }

        .stat-card:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        .stat-card span {
            font-size: 0.83rem;
            color: var(--text-muted);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .stat-card h3 {
            font-size: 1.8rem;
            font-weight: 800;
            margin-top: 0.35rem;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 360px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            padding: 1.6rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            font-weight: 800;
            margin-bottom: 1.25rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
            color: var(--text-main);
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.95rem 0.8rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.91rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            background: var(--surface-inner);
        }

        th:first-child { border-top-left-radius: 12px; }
        th:last-child { border-top-right-radius: 12px; }

        .table-book-title {
            display: block;
            color: var(--text-main);
            font-weight: 700;
        }

        .table-book-author {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .table-shelf {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 5px;
        }

        .stock-val {
            min-width: 26px;
            text-align: center;
            font-weight: 700;
        }

        .stock-val.in { color: var(--stock-in-text); }
        .stock-val.out { color: var(--stock-out-text); }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            padding: 0.25rem 0.45rem;
            border-radius: 12px;
        }

        .stock-btn {
            border: 1px solid var(--border);
            background: var(--surface-input);
            color: var(--text-main);
            width: 26px;
            height: 26px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.18s ease;
        }

        .stock-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
            color: #FFFFFF;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 0.9rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        .search-bar #searchInput {
            grid-column: 1 / -1;
        }

        .price-range-group {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .price-range-group input {
            min-width: 0;
        }

        .stock-checkbox-label {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.65rem 1rem;
            border-radius: var(--radius-pill);
            background: var(--surface-inner);
            border: 1px solid var(--border);
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-secondary);
            cursor: pointer;
            white-space: nowrap;
            transition: border-color 0.2s ease;
        }

        .stock-checkbox-label:hover {
            border-color: var(--border-hover);
        }

        .stock-checkbox-label input {
            width: 16px;
            height: 16px;
            accent-color: var(--pink-vivid);
        }

        @media (max-width: 850px) {
            header {
                padding: 0.85rem 1rem;
            }
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.35rem;
        }

        .book-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            padding: 1.45rem;
            box-shadow: var(--shadow-card);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
            border-color: var(--border-hover);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.75rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.16);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.26);
        }

        [data-theme="light"] .category-tag {
            background: rgba(106, 27, 154, 0.09);
            color: var(--purple);
        }

        .stock-badge {
            font-size: 0.76rem;
            font-weight: 700;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            border: 1px solid transparent;
        }

        .stock-in {
            background: var(--stock-in-bg);
            color: var(--stock-in-text);
            border-color: var(--stock-in-border);
        }

        .stock-out {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border-color: var(--stock-out-border);
        }

        .book-title {
            font-size: 1.18rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.88rem;
            color: var(--text-secondary);
            margin-bottom: 1rem;
        }

        .shop-info {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            padding: 0.9rem 1rem;
            margin-bottom: 1.1rem;
            font-size: 0.84rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.3rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.2rem;
            line-height: 1.4;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.85rem;
            border-top: 1px solid var(--border);
        }

        .price-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        .price-tag {
            font-size: 1.4rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem 1.5rem;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .empty-state h3 {
            color: var(--text-main);
            font-size: 1.1rem;
        }

        .alert {
            padding: 0.8rem 1rem;
            border-radius: var(--radius-control);
            font-size: 0.87rem;
            margin-bottom: 1rem;
            font-weight: 600;
            border: 1px solid transparent;
        }

        .alert-error {
            background: var(--alert-err-bg);
            color: var(--alert-err-text);
            border-color: var(--stock-out-border);
        }

        .alert-success {
            background: var(--alert-ok-bg);
            color: var(--alert-ok-text);
            border-color: var(--stock-in-border);
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.55rem;
            margin-top: 0.9rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.62rem 0.8rem;
            border-radius: var(--radius-control);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-fav:hover {
            border-color: var(--border-hover);
            background: rgba(244, 63, 94, 0.14);
            color: var(--pink-neon);
            transform: translateY(-2px);
        }

        .btn-fav.active {
            background: rgba(244, 63, 94, 0.18);
            border-color: rgba(244, 63, 94, 0.48);
            color: var(--pink-neon);
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.62rem 0.85rem;
            border-radius: var(--radius-control);
            border: none;
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 8px 22px rgba(216, 27, 96, 0.32);
            transition: all 0.2s ease;
        }

        .btn-cart:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-cart:disabled {
            background: var(--surface-inner);
            color: var(--text-muted);
            border: 1px solid var(--border);
            box-shadow: none;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.72rem;
            font-weight: 800;
            padding: 0.12rem 0.48rem;
            border-radius: var(--radius-pill);
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-title {
            font-size: 1.55rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            padding: 0.4rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-pill);
            flex-wrap: wrap;
        }

        .profile-tab-btn {
            flex: 1;
            padding: 0.6rem 1rem;
            border-radius: var(--radius-pill);
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .profile-tab-btn.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.34);
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1.05rem 1.15rem;
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            margin-bottom: 0.85rem;
            background: var(--surface-inner);
            flex-wrap: wrap;
            transition: border-color 0.2s ease;
        }

        .profile-item:hover {
            border-color: var(--border-hover);
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.2rem;
        }

        .profile-item-price {
            color: var(--cyan) !important;
            font-weight: 700;
        }

        [data-theme="light"] .profile-item-price {
            color: var(--purple) !important;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1.15rem;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn-confirm {
            background: var(--grad-success);
            color: #FFFFFF;
            width: auto;
            box-shadow: 0 10px 26px rgba(16, 185, 129, 0.34);
        }

        .btn-confirm:hover {
            transform: translateY(-2px);
            box-shadow: 0 14px 30px rgba(6, 182, 212, 0.42);
        }
    </style>
</head>
<body>

    <!-- Piya Arka Plan Atmosferi -->
    <div class="ambient-bg" aria-hidden="true">
        <div class="ambient-orb orb-purple"></div>
        <div class="ambient-orb orb-fuchsia"></div>
        <div class="ambient-orb orb-cyan"></div>
    </div>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            <span class="piya-logo-icon" aria-hidden="true">
                <svg width="26" height="26" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="piyaNeonGrad" x1="4" y1="6" x2="28" y2="26" gradientUnits="userSpaceOnUse">
                            <stop offset="0%" stop-color="#38BDF8"/>
                            <stop offset="50%" stop-color="#A855F7"/>
                            <stop offset="100%" stop-color="#FF2E93"/>
                        </linearGradient>
                        <filter id="piyaGlow" x="-30%" y="-30%" width="160%" height="160%">
                            <feGaussianBlur stdDeviation="2.2" result="blur"/>
                            <feMerge>
                                <feMergeNode in="blur"/>
                                <feMergeNode in="SourceGraphic"/>
                            </feMerge>
                        </filter>
                    </defs>
                    <!-- Dış Neon Tüp -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <!-- İnce Beyaz Işık Çekirdeği -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </span>
            <span class="logo-text">KitapBul</span>
        </div>

        <div class="header-right">
            <div id="userBar" class="user-bar hidden">
                <span id="welcomeText" class="welcome-name"></span>
                <span id="roleBadge" class="role-badge"></span>
                <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
                <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                    👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
                </button>
                <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
            </div>
            <button id="themeToggleBtn" class="theme-toggle" onclick="toggleTheme()" title="Tema Değiştir">
                ☀️ Açık Mod
            </button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-banner">
                <h1>Yerel Kitabevi Rehberi</h1>
                <p>Hangi kitap hangi dükkanda, kaç adet ve ne kadara anında öğrenin.</p>
            </div>

            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.85rem; font-weight:600; color:var(--text-secondary); margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="shopFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Dükkanlar</option>
                </select>

                <div class="price-range-group">
                    <input type="number" id="minPriceFilter" class="form-control" min="0" step="1" placeholder="Min ₺" oninput="renderUserBooks()">
                    <span style="color:var(--text-muted); font-weight:700;">-</span>
                    <input type="number" id="maxPriceFilter" class="form-control" min="0" step="1" placeholder="Max ₺" oninput="renderUserBooks()">
                </div>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                </select>

                <label class="stock-checkbox-label">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 class="profile-title">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled>
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <script>
        // Piya Tema Yönetimi (Varsayılan: Piya Gece Neon Modu)
        function applyTheme(theme) {
            const safeTheme = theme === 'light' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', safeTheme);
            localStorage.setItem('kb_theme', safeTheme);
            const btn = document.getElementById('themeToggleBtn');
            if (btn) {
                btn.textContent = safeTheme === 'dark' ? '☀️ Açık Mod' : '🌙 Gece Neon';
            }
        }

        function toggleTheme() {
            const current = document.documentElement.getAttribute('data-theme') || 'dark';
            applyTheme(current === 'dark' ? 'light' : 'dark');
        }

        // Varsayılan Başlangıç Verileri (İlk açılışta localStorage boşsa yüklenir)
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';
        let lastShopListSignature = '';

        // Uygulama Başlatma
        function initApp() {
            applyTheme(localStorage.getItem('kb_theme') || 'dark');

            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            saveData();

            if (storedSession) {
                currentUser = JSON.parse(storedSession);
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            saveData();
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            updateNavCartBadge();
        }

        function saveData() {
            localStorage.setItem('kb_users', JSON.stringify(users));
            localStorage.setItem('kb_books', JSON.stringify(books));
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';

            const newBook = {
                id: 'b_' + Date.now(),
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:var(--text-muted);">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong class="table-book-title">${escapeHtml(book.title)}</strong>
                        <span class="table-book-author">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div class="table-shelf">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span class="stock-val ${book.stock > 0 ? 'in' : 'out'}">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:98px; padding:0.4rem 0.6rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Dükkan Seçimi Filtresini Güncelle
        function populateShopFilter() {
            const shopSelect = document.getElementById('shopFilter');
            if (!shopSelect) return;

            const shopSet = new Set();
            users.forEach(u => {
                if (u.role === 'owner' && u.shopName) shopSet.add(u.shopName);
            });
            books.forEach(b => {
                if (b.shopName) shopSet.add(b.shopName);
            });

            const sortedShops = Array.from(shopSet).sort((a, b) => a.localeCompare(b, 'tr'));
            const signature = sortedShops.join('|');
            if (signature === lastShopListSignature) return;

            lastShopListSignature = signature;
            const currentVal = shopSelect.value;

            shopSelect.innerHTML = `<option value="all">Tüm Dükkanlar</option>` +
                sortedShops.map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`).join('');

            shopSelect.value = sortedShops.includes(currentVal) ? currentVal : 'all';
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            populateShopFilter();

            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const selectedShop = document.getElementById('shopFilter').value;
            const minPriceVal = document.getElementById('minPriceFilter').value;
            const maxPriceVal = document.getElementById('maxPriceFilter').value;
            const minPrice = minPriceVal !== '' ? parseFloat(minPriceVal) : null;
            const maxPrice = maxPriceVal !== '' ? parseFloat(maxPriceVal) : null;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesShop = selectedShop === 'all' || b.shopName === selectedShop;
                const matchesMinPrice = minPrice === null || isNaN(minPrice) || b.price >= minPrice;
                const matchesMaxPrice = maxPrice === null || isNaN(maxPrice) || b.price <= maxPrice;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesShop && matchesMinPrice && matchesMaxPrice && matchesStock;
            });

            if (sort === 'priceAsc') filtered.sort((a, b) => a.price - b.price);
            if (sort === 'priceDesc') filtered.sort((a, b) => b.price - a.price);
            if (sort === 'stockDesc') filtered.sort((a, b) => b.stock - a.stock);

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span class="price-label">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                book.stock = Math.max(0, book.stock - item.qty);
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span class="profile-item-price">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.55rem; flex-wrap:wrap;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-confirm" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span class="profile-item-price">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>


YZ SORDUĞUM: şimdi sitede var olan sıralama özelikklerine ek olarak en çok satanlardan gibi sıralama özellikleri ekle ve bunların işlevsel olduğuna(sadece grüntü butonu olmadığına)emin ol.başka şeylere dokunma

VERDİĞİ CEVAP: Mevcut tasarım ve özelliklere dokunmadan sıralama menüsüne gerçek verilerle çalışan En Çok Satanlar (sipariş onaylandıkça artar), En Çok Beğenilenler (tüm kullanıcıların beğenilerini sayar), En Yeni Eklenenler ve İsim (A → Z / Z → A) seçenekleri eklendi; satış ve beğeni sayılarının takibi için kartlara küçük sayaç bilgisi yerleştirildi:Mevcut tasarım ve özelliklere dokunmadan sıralama menüsüne gerçek verilerle çalışan En Çok Satanlar (sipariş onaylandıkça artar), En Çok Beğenilenler (tüm kullanıcıların beğenilerini sayar), En Yeni Eklenenler ve İsim (A → Z / Z → A) seçenekleri eklendi; satış ve beğeni sayılarının takibi için kartlara küçük sayaç bilgisi yerleştirildi:
<!DOCTYPE html>
<html lang="tr" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root,
        [data-theme="dark"] {
            color-scheme: dark;
            --bg-main: #140A26;
            --bg-deep: #0B0516;
            --surface-card: rgba(30, 16, 56, 0.74);
            --surface-opaque: #1D1036;
            --surface-inner: rgba(18, 9, 36, 0.68);
            --surface-input: rgba(14, 7, 28, 0.78);
            --surface-header: rgba(20, 10, 38, 0.78);
            --surface-hover: rgba(168, 85, 247, 0.14);

            --border: rgba(186, 130, 255, 0.18);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #F8F5FF;
            --text-secondary: #C6B8E2;
            --text-muted: #8F7EB3;

            --purple-deep: #4A148C;
            --purple: #6A1B9A;
            --purple-bright: #A855F7;
            --pink-deep: #880E4F;
            --pink: #D81B60;
            --pink-vivid: #E91E63;
            --pink-neon: #FF2E93;
            --cyan: #38BDF8;
            --gold-start: #FFB300;
            --gold-end: #F59E0B;
            --gold-text: #1A0B2E;
            --success: #10B981;
            --danger: #F43F5E;

            --grad-primary: linear-gradient(135deg, #6A1B9A 0%, #D81B60 55%, #FF2E93 100%);
            --grad-neon: linear-gradient(95deg, #38BDF8 0%, #A855F7 48%, #FF2E93 100%);
            --grad-banner: linear-gradient(135deg, #4A148C, #880E4F);
            --grad-success: linear-gradient(135deg, #059669 0%, #10B981 55%, #06B6D4 100%);
            --grad-gold: linear-gradient(135deg, #FFB300, #F59E0B);

            --radius-card: 24px;
            --radius-control: 15px;
            --radius-inner: 16px;
            --radius-pill: 999px;

            --shadow-card: 0 20px 50px rgba(7, 2, 18, 0.45);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.42);
            --shadow-btn-hover: 0 14px 34px rgba(255, 46, 147, 0.52);

            --stock-in-bg: rgba(16, 185, 129, 0.16);
            --stock-in-text: #34D399;
            --stock-in-border: rgba(16, 185, 129, 0.35);
            --stock-out-bg: rgba(244, 63, 94, 0.16);
            --stock-out-text: #FDA4AF;
            --stock-out-border: rgba(244, 63, 94, 0.35);

            --alert-err-bg: rgba(244, 63, 94, 0.16);
            --alert-err-text: #FDA4AF;
            --alert-ok-bg: rgba(16, 185, 129, 0.16);
            --alert-ok-text: #6EE7B7;

            --orb-opacity: 0.42;
        }

        [data-theme="light"] {
            color-scheme: light;
            --bg-main: #F9F7FC;
            --bg-deep: #F1ECF9;
            --surface-card: rgba(255, 255, 255, 0.92);
            --surface-opaque: #FFFFFF;
            --surface-inner: #F6F2FC;
            --surface-input: #FFFFFF;
            --surface-header: rgba(255, 255, 255, 0.86);
            --surface-hover: rgba(106, 27, 154, 0.07);

            --border: rgba(106, 27, 154, 0.14);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #1E1035;
            --text-secondary: #534173;
            --text-muted: #7C6A9C;

            --shadow-card: 0 16px 42px rgba(74, 20, 140, 0.09);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.32);
            --shadow-btn-hover: 0 14px 32px rgba(216, 27, 96, 0.44);

            --stock-in-bg: rgba(16, 185, 129, 0.13);
            --stock-in-text: #047857;
            --stock-in-border: rgba(16, 185, 129, 0.28);
            --stock-out-bg: rgba(244, 63, 94, 0.12);
            --stock-out-text: #BE123C;
            --stock-out-border: rgba(244, 63, 94, 0.28);

            --alert-err-bg: rgba(244, 63, 94, 0.12);
            --alert-err-text: #BE123C;
            --alert-ok-bg: rgba(16, 185, 129, 0.13);
            --alert-ok-text: #047857;

            --orb-opacity: 0.18;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
        }

        body {
            background: radial-gradient(circle at top center, var(--bg-main) 0%, var(--bg-deep) 100%);
            background-color: var(--bg-main);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-x: hidden;
            transition: background-color 0.25s ease, color 0.25s ease;
        }

        h1, h2, h3, .logo-text, .book-title {
            letter-spacing: -0.02em;
        }

        /* Piya Ambient Işık Küreleri */
        .ambient-bg {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .ambient-orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(110px);
            opacity: var(--orb-opacity);
            transition: opacity 0.3s ease;
        }

        .orb-purple {
            width: 460px;
            height: 460px;
            background: #6A1B9A;
            top: -140px;
            left: -120px;
        }

        .orb-fuchsia {
            width: 440px;
            height: 440px;
            background: #D81B60;
            bottom: -150px;
            right: -120px;
        }

        .orb-cyan {
            width: 340px;
            height: 340px;
            background: #38BDF8;
            top: 32%;
            right: -110px;
            opacity: calc(var(--orb-opacity) * 0.65);
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--surface-header);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-bottom: 1px solid var(--border);
            padding: 0.9rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            user-select: none;
        }

        .piya-logo-icon {
            width: 42px;
            height: 42px;
            border-radius: 24%;
            background: #140A26;
            border: 1px solid rgba(186, 130, 255, 0.28);
            box-shadow: 0 6px 20px rgba(106, 27, 154, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .logo-text {
            font-size: 1.45rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            flex-wrap: wrap;
        }

        .welcome-name {
            font-weight: 700;
            font-size: 0.92rem;
            color: var(--text-main);
        }

        .role-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.35rem 0.85rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.18);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.32);
        }

        [data-theme="light"] .role-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
        }

        .role-badge.owner {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
            box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
        }

        .theme-toggle {
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.5rem 0.9rem;
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .theme-toggle:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1220px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem 3rem;
            position: relative;
            z-index: 1;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 470px;
            margin: 2rem auto;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-banner {
            background: var(--grad-banner);
            padding: 1.5rem 1.75rem;
            color: #F8F5FF;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .auth-banner h1 {
            font-size: 1.35rem;
            font-weight: 800;
            margin-bottom: 0.25rem;
        }

        .auth-banner p {
            font-size: 0.86rem;
            color: rgba(248, 245, 255, 0.84);
        }

        .auth-tabs {
            display: flex;
            gap: 0.4rem;
            padding: 0.6rem;
            margin: 1.25rem 1.75rem 0;
            background: var(--surface-inner);
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
        }

        .auth-tab {
            flex: 1;
            padding: 0.65rem 1rem;
            text-align: center;
            font-weight: 700;
            font-size: 0.9rem;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            border-radius: var(--radius-pill);
            background: transparent;
            transition: all 0.2s ease;
        }

        .auth-tab.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.35);
        }

        .auth-body {
            padding: 1.5rem 1.75rem 1.85rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 0.45rem;
            color: var(--text-secondary);
        }

        .form-control {
            width: 100%;
            padding: 0.75rem 0.95rem;
            background: var(--surface-input);
            color: var(--text-main);
            border: 1px solid var(--border);
            border-radius: var(--radius-control);
            font-size: 0.93rem;
            transition: border-color 0.2s ease, box-shadow 0.2s ease;
            outline: none;
        }

        .form-control::placeholder {
            color: var(--text-muted);
        }

        .form-control:focus {
            border-color: var(--border-hover);
            box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.18);
        }

        .form-control:disabled {
            opacity: 0.65;
            cursor: not-allowed;
        }

        select.form-control option {
            background-color: var(--surface-opaque);
            color: var(--text-main);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.2rem;
        }

        .role-option {
            border: 1.5px solid var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 0.9rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .role-option:hover {
            border-color: var(--border-hover);
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.14);
            box-shadow: 0 0 0 1px rgba(255, 46, 147, 0.25);
        }

        .role-option strong {
            display: block;
            font-size: 0.93rem;
            color: var(--text-main);
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            padding: 0.78rem 1.25rem;
            border-radius: var(--radius-control);
            font-weight: 700;
            font-size: 0.93rem;
            cursor: pointer;
            border: none;
            transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease;
        }

        .btn-primary {
            background: var(--grad-primary);
            color: #FFFFFF;
            width: 100%;
            box-shadow: var(--shadow-btn);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-outline {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.52rem 0.95rem;
            font-size: 0.84rem;
            border-radius: var(--radius-pill);
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
            background: var(--surface-hover);
            transform: translateY(-2px);
        }

        .btn-danger {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border: 1px solid var(--stock-out-border);
            padding: 0.45rem 0.8rem;
            font-size: 0.8rem;
            border-radius: 12px;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: #FFFFFF;
            border-color: var(--danger);
            transform: translateY(-1px);
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 1.75rem;
        }

        .stat-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem 1.6rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            transition: border-color 0.2s ease, transform 0.2s ease;
        }

        .stat-card:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        .stat-card span {
            font-size: 0.83rem;
            color: var(--text-muted);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .stat-card h3 {
            font-size: 1.8rem;
            font-weight: 800;
            margin-top: 0.35rem;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 360px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            padding: 1.6rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            font-weight: 800;
            margin-bottom: 1.25rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
            color: var(--text-main);
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.95rem 0.8rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.91rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            background: var(--surface-inner);
        }

        th:first-child { border-top-left-radius: 12px; }
        th:last-child { border-top-right-radius: 12px; }

        .table-book-title {
            display: block;
            color: var(--text-main);
            font-weight: 700;
        }

        .table-book-author {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .table-shelf {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 5px;
        }

        .stock-val {
            min-width: 26px;
            text-align: center;
            font-weight: 700;
        }

        .stock-val.in { color: var(--stock-in-text); }
        .stock-val.out { color: var(--stock-out-text); }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            padding: 0.25rem 0.45rem;
            border-radius: 12px;
        }

        .stock-btn {
            border: 1px solid var(--border);
            background: var(--surface-input);
            color: var(--text-main);
            width: 26px;
            height: 26px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.18s ease;
        }

        .stock-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
            color: #FFFFFF;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 0.9rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        .search-bar #searchInput {
            grid-column: 1 / -1;
        }

        .price-range-group {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .price-range-group input {
            min-width: 0;
        }

        .stock-checkbox-label {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.65rem 1rem;
            border-radius: var(--radius-pill);
            background: var(--surface-inner);
            border: 1px solid var(--border);
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-secondary);
            cursor: pointer;
            white-space: nowrap;
            transition: border-color 0.2s ease;
        }

        .stock-checkbox-label:hover {
            border-color: var(--border-hover);
        }

        .stock-checkbox-label input {
            width: 16px;
            height: 16px;
            accent-color: var(--pink-vivid);
        }

        @media (max-width: 850px) {
            header {
                padding: 0.85rem 1rem;
            }
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.35rem;
        }

        .book-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            padding: 1.45rem;
            box-shadow: var(--shadow-card);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
            border-color: var(--border-hover);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.75rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.16);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.26);
        }

        [data-theme="light"] .category-tag {
            background: rgba(106, 27, 154, 0.09);
            color: var(--purple);
        }

        .stock-badge {
            font-size: 0.76rem;
            font-weight: 700;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            border: 1px solid transparent;
        }

        .stock-in {
            background: var(--stock-in-bg);
            color: var(--stock-in-text);
            border-color: var(--stock-in-border);
        }

        .stock-out {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border-color: var(--stock-out-border);
        }

        .book-title {
            font-size: 1.18rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.88rem;
            color: var(--text-secondary);
            margin-bottom: 0.65rem;
        }

        .book-metrics {
            display: flex;
            align-items: center;
            gap: 0.85rem;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 0.9rem;
        }

        .shop-info {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            padding: 0.9rem 1rem;
            margin-bottom: 1.1rem;
            font-size: 0.84rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.3rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.2rem;
            line-height: 1.4;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.85rem;
            border-top: 1px solid var(--border);
        }

        .price-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        .price-tag {
            font-size: 1.4rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem 1.5rem;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .empty-state h3 {
            color: var(--text-main);
            font-size: 1.1rem;
        }

        .alert {
            padding: 0.8rem 1rem;
            border-radius: var(--radius-control);
            font-size: 0.87rem;
            margin-bottom: 1rem;
            font-weight: 600;
            border: 1px solid transparent;
        }

        .alert-error {
            background: var(--alert-err-bg);
            color: var(--alert-err-text);
            border-color: var(--stock-out-border);
        }

        .alert-success {
            background: var(--alert-ok-bg);
            color: var(--alert-ok-text);
            border-color: var(--stock-in-border);
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.55rem;
            margin-top: 0.9rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.62rem 0.8rem;
            border-radius: var(--radius-control);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-fav:hover {
            border-color: var(--border-hover);
            background: rgba(244, 63, 94, 0.14);
            color: var(--pink-neon);
            transform: translateY(-2px);
        }

        .btn-fav.active {
            background: rgba(244, 63, 94, 0.18);
            border-color: rgba(244, 63, 94, 0.48);
            color: var(--pink-neon);
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.62rem 0.85rem;
            border-radius: var(--radius-control);
            border: none;
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 8px 22px rgba(216, 27, 96, 0.32);
            transition: all 0.2s ease;
        }

        .btn-cart:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-cart:disabled {
            background: var(--surface-inner);
            color: var(--text-muted);
            border: 1px solid var(--border);
            box-shadow: none;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.72rem;
            font-weight: 800;
            padding: 0.12rem 0.48rem;
            border-radius: var(--radius-pill);
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-title {
            font-size: 1.55rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            padding: 0.4rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-pill);
            flex-wrap: wrap;
        }

        .profile-tab-btn {
            flex: 1;
            padding: 0.6rem 1rem;
            border-radius: var(--radius-pill);
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .profile-tab-btn.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.34);
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1.05rem 1.15rem;
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            margin-bottom: 0.85rem;
            background: var(--surface-inner);
            flex-wrap: wrap;
            transition: border-color 0.2s ease;
        }

        .profile-item:hover {
            border-color: var(--border-hover);
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.2rem;
        }

        .profile-item-price {
            color: var(--cyan) !important;
            font-weight: 700;
        }

        [data-theme="light"] .profile-item-price {
            color: var(--purple) !important;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1.15rem;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn-confirm {
            background: var(--grad-success);
            color: #FFFFFF;
            width: auto;
            box-shadow: 0 10px 26px rgba(16, 185, 129, 0.34);
        }

        .btn-confirm:hover {
            transform: translateY(-2px);
            box-shadow: 0 14px 30px rgba(6, 182, 212, 0.42);
        }
    </style>
</head>
<body>

    <!-- Piya Arka Plan Atmosferi -->
    <div class="ambient-bg" aria-hidden="true">
        <div class="ambient-orb orb-purple"></div>
        <div class="ambient-orb orb-fuchsia"></div>
        <div class="ambient-orb orb-cyan"></div>
    </div>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            <span class="piya-logo-icon" aria-hidden="true">
                <svg width="26" height="26" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="piyaNeonGrad" x1="4" y1="6" x2="28" y2="26" gradientUnits="userSpaceOnUse">
                            <stop offset="0%" stop-color="#38BDF8"/>
                            <stop offset="50%" stop-color="#A855F7"/>
                            <stop offset="100%" stop-color="#FF2E93"/>
                        </linearGradient>
                        <filter id="piyaGlow" x="-30%" y="-30%" width="160%" height="160%">
                            <feGaussianBlur stdDeviation="2.2" result="blur"/>
                            <feMerge>
                                <feMergeNode in="blur"/>
                                <feMergeNode in="SourceGraphic"/>
                            </feMerge>
                        </filter>
                    </defs>
                    <!-- Dış Neon Tüp -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <!-- İnce Beyaz Işık Çekirdeği -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </span>
            <span class="logo-text">KitapBul</span>
        </div>

        <div class="header-right">
            <div id="userBar" class="user-bar hidden">
                <span id="welcomeText" class="welcome-name"></span>
                <span id="roleBadge" class="role-badge"></span>
                <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
                <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                    👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
                </button>
                <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
            </div>
            <button id="themeToggleBtn" class="theme-toggle" onclick="toggleTheme()" title="Tema Değiştir">
                ☀️ Açık Mod
            </button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-banner">
                <h1>Yerel Kitabevi Rehberi</h1>
                <p>Hangi kitap hangi dükkanda, kaç adet ve ne kadara anında öğrenin.</p>
            </div>

            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.85rem; font-weight:600; color:var(--text-secondary); margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="shopFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Dükkanlar</option>
                </select>

                <div class="price-range-group">
                    <input type="number" id="minPriceFilter" class="form-control" min="0" step="1" placeholder="Min ₺" oninput="renderUserBooks()">
                    <span style="color:var(--text-muted); font-weight:700;">-</span>
                    <input type="number" id="maxPriceFilter" class="form-control" min="0" step="1" placeholder="Max ₺" oninput="renderUserBooks()">
                </div>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="bestSellers">En Çok Satanlar</option>
                    <option value="mostLiked">En Çok Beğenilenler</option>
                    <option value="newest">En Yeni Eklenenler</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                    <option value="titleAsc">İsim: A → Z</option>
                    <option value="titleDesc">İsim: Z → A</option>
                </select>

                <label class="stock-checkbox-label">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 class="profile-title">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled>
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <script>
        // Piya Tema Yönetimi (Varsayılan: Piya Gece Neon Modu)
        function applyTheme(theme) {
            const safeTheme = theme === 'light' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', safeTheme);
            localStorage.setItem('kb_theme', safeTheme);
            const btn = document.getElementById('themeToggleBtn');
            if (btn) {
                btn.textContent = safeTheme === 'dark' ? '☀️ Açık Mod' : '🌙 Gece Neon';
            }
        }

        function toggleTheme() {
            const current = document.documentElement.getAttribute('data-theme') || 'dark';
            applyTheme(current === 'dark' ? 'light' : 'dark');
        }

        // Varsayılan Başlangıç Verileri (İlk açılışta localStorage boşsa yüklenir)
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';
        let lastShopListSignature = '';

        // Uygulama Başlatma
        function initApp() {
            applyTheme(localStorage.getItem('kb_theme') || 'dark');

            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            users.forEach(ensureUserFields);
            books.forEach(ensureBookFields);

            saveData();

            if (storedSession) {
                currentUser = JSON.parse(storedSession);
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
        }

        function ensureBookFields(book) {
            if (typeof book.soldCount !== 'number' || isNaN(book.soldCount)) {
                book.soldCount = 0;
            }
            if (typeof book.createdAt !== 'number' || isNaN(book.createdAt)) {
                const idMatch = String(book.id || '').match(/^b_(\d+)$/);
                book.createdAt = idMatch ? parseInt(idMatch[1], 10) : 0;
            }
        }

        function getBookLikeCount(bookId) {
            return users.reduce((count, u) => {
                return count + (Array.isArray(u.favorites) && u.favorites.includes(bookId) ? 1 : 0);
            }, 0);
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            saveData();
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            updateNavCartBadge();
        }

        function saveData() {
            localStorage.setItem('kb_users', JSON.stringify(users));
            localStorage.setItem('kb_books', JSON.stringify(books));
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            localStorage.setItem('kb_session', JSON.stringify(currentUser));
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';
            const now = Date.now();

            const newBook = {
                id: 'b_' + now,
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf,
                soldCount: 0,
                createdAt: now
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:var(--text-muted);">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong class="table-book-title">${escapeHtml(book.title)}</strong>
                        <span class="table-book-author">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div class="table-shelf">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span class="stock-val ${book.stock > 0 ? 'in' : 'out'}">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:98px; padding:0.4rem 0.6rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Dükkan Seçimi Filtresini Güncelle
        function populateShopFilter() {
            const shopSelect = document.getElementById('shopFilter');
            if (!shopSelect) return;

            const shopSet = new Set();
            users.forEach(u => {
                if (u.role === 'owner' && u.shopName) shopSet.add(u.shopName);
            });
            books.forEach(b => {
                if (b.shopName) shopSet.add(b.shopName);
            });

            const sortedShops = Array.from(shopSet).sort((a, b) => a.localeCompare(b, 'tr'));
            const signature = sortedShops.join('|');
            if (signature === lastShopListSignature) return;

            lastShopListSignature = signature;
            const currentVal = shopSelect.value;

            shopSelect.innerHTML = `<option value="all">Tüm Dükkanlar</option>` +
                sortedShops.map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`).join('');

            shopSelect.value = sortedShops.includes(currentVal) ? currentVal : 'all';
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            populateShopFilter();

            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const selectedShop = document.getElementById('shopFilter').value;
            const minPriceVal = document.getElementById('minPriceFilter').value;
            const maxPriceVal = document.getElementById('maxPriceFilter').value;
            const minPrice = minPriceVal !== '' ? parseFloat(minPriceVal) : null;
            const maxPrice = maxPriceVal !== '' ? parseFloat(maxPriceVal) : null;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                ensureBookFields(b);
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesShop = selectedShop === 'all' || b.shopName === selectedShop;
                const matchesMinPrice = minPrice === null || isNaN(minPrice) || b.price >= minPrice;
                const matchesMaxPrice = maxPrice === null || isNaN(maxPrice) || b.price <= maxPrice;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesShop && matchesMinPrice && matchesMaxPrice && matchesStock;
            });

            if (sort === 'bestSellers') {
                filtered.sort((a, b) => (b.soldCount - a.soldCount) || (getBookLikeCount(b.id) - getBookLikeCount(a.id)));
            } else if (sort === 'mostLiked') {
                filtered.sort((a, b) => (getBookLikeCount(b.id) - getBookLikeCount(a.id)) || (b.soldCount - a.soldCount));
            } else if (sort === 'newest') {
                filtered.sort((a, b) => b.createdAt - a.createdAt);
            } else if (sort === 'priceAsc') {
                filtered.sort((a, b) => a.price - b.price);
            } else if (sort === 'priceDesc') {
                filtered.sort((a, b) => b.price - a.price);
            } else if (sort === 'stockDesc') {
                filtered.sort((a, b) => b.stock - a.stock);
            } else if (sort === 'titleAsc') {
                filtered.sort((a, b) => a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'titleDesc') {
                filtered.sort((a, b) => b.title.localeCompare(a.title, 'tr'));
            }

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const likeCount = getBookLikeCount(book.id);
                const soldCount = book.soldCount || 0;
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>
                        <div class="book-metrics">
                            <span>🔥 ${soldCount} Satış</span>
                            <span>❤️ ${likeCount} Beğeni</span>
                        </div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span class="price-label">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                ensureBookFields(book);
                book.stock = Math.max(0, book.stock - item.qty);
                book.soldCount += item.qty;
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span class="profile-item-price">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.55rem; flex-wrap:wrap;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-confirm" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span class="profile-item-price">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>

YZ SORDUĞUM:şimdi sitede dükkan sahiplerinin dükkanlarının resmini paylaşabilmeleri için bir fotoğraf paylaşma özelliği ekle.5 adet fotoğraf sınırı olsun.tüm görsel dosyalarını desteklesin.

VERDİĞİ CEVAP: Dükkan sahiplerinin en fazla 5 adet fotoğraf paylaşabilmesi için Dükkan Fotoğrafları yönetim paneli ve kullanıcıların bu fotoğrafları büyük ekranda gezebilmesi için galeri (lightbox) penceresi eklendi. image/* desteğiyle tüm görsel formatları yüklenebilir, büyük görseller tarayıcı hafızasını zorlamadan otomatik optimize edilir ve mevcut tüm özellikler aynen korunur:
<!DOCTYPE html>
<html lang="tr" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root,
        [data-theme="dark"] {
            color-scheme: dark;
            --bg-main: #140A26;
            --bg-deep: #0B0516;
            --surface-card: rgba(30, 16, 56, 0.74);
            --surface-opaque: #1D1036;
            --surface-inner: rgba(18, 9, 36, 0.68);
            --surface-input: rgba(14, 7, 28, 0.78);
            --surface-header: rgba(20, 10, 38, 0.78);
            --surface-hover: rgba(168, 85, 247, 0.14);

            --border: rgba(186, 130, 255, 0.18);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #F8F5FF;
            --text-secondary: #C6B8E2;
            --text-muted: #8F7EB3;

            --purple-deep: #4A148C;
            --purple: #6A1B9A;
            --purple-bright: #A855F7;
            --pink-deep: #880E4F;
            --pink: #D81B60;
            --pink-vivid: #E91E63;
            --pink-neon: #FF2E93;
            --cyan: #38BDF8;
            --gold-start: #FFB300;
            --gold-end: #F59E0B;
            --gold-text: #1A0B2E;
            --success: #10B981;
            --danger: #F43F5E;

            --grad-primary: linear-gradient(135deg, #6A1B9A 0%, #D81B60 55%, #FF2E93 100%);
            --grad-neon: linear-gradient(95deg, #38BDF8 0%, #A855F7 48%, #FF2E93 100%);
            --grad-banner: linear-gradient(135deg, #4A148C, #880E4F);
            --grad-success: linear-gradient(135deg, #059669 0%, #10B981 55%, #06B6D4 100%);
            --grad-gold: linear-gradient(135deg, #FFB300, #F59E0B);

            --radius-card: 24px;
            --radius-control: 15px;
            --radius-inner: 16px;
            --radius-pill: 999px;

            --shadow-card: 0 20px 50px rgba(7, 2, 18, 0.45);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.42);
            --shadow-btn-hover: 0 14px 34px rgba(255, 46, 147, 0.52);

            --stock-in-bg: rgba(16, 185, 129, 0.16);
            --stock-in-text: #34D399;
            --stock-in-border: rgba(16, 185, 129, 0.35);
            --stock-out-bg: rgba(244, 63, 94, 0.16);
            --stock-out-text: #FDA4AF;
            --stock-out-border: rgba(244, 63, 94, 0.35);

            --alert-err-bg: rgba(244, 63, 94, 0.16);
            --alert-err-text: #FDA4AF;
            --alert-ok-bg: rgba(16, 185, 129, 0.16);
            --alert-ok-text: #6EE7B7;

            --orb-opacity: 0.42;
        }

        [data-theme="light"] {
            color-scheme: light;
            --bg-main: #F9F7FC;
            --bg-deep: #F1ECF9;
            --surface-card: rgba(255, 255, 255, 0.92);
            --surface-opaque: #FFFFFF;
            --surface-inner: #F6F2FC;
            --surface-input: #FFFFFF;
            --surface-header: rgba(255, 255, 255, 0.86);
            --surface-hover: rgba(106, 27, 154, 0.07);

            --border: rgba(106, 27, 154, 0.14);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #1E1035;
            --text-secondary: #534173;
            --text-muted: #7C6A9C;

            --shadow-card: 0 16px 42px rgba(74, 20, 140, 0.09);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.32);
            --shadow-btn-hover: 0 14px 32px rgba(216, 27, 96, 0.44);

            --stock-in-bg: rgba(16, 185, 129, 0.13);
            --stock-in-text: #047857;
            --stock-in-border: rgba(16, 185, 129, 0.28);
            --stock-out-bg: rgba(244, 63, 94, 0.12);
            --stock-out-text: #BE123C;
            --stock-out-border: rgba(244, 63, 94, 0.28);

            --alert-err-bg: rgba(244, 63, 94, 0.12);
            --alert-err-text: #BE123C;
            --alert-ok-bg: rgba(16, 185, 129, 0.13);
            --alert-ok-text: #047857;

            --orb-opacity: 0.18;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
        }

        body {
            background: radial-gradient(circle at top center, var(--bg-main) 0%, var(--bg-deep) 100%);
            background-color: var(--bg-main);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-x: hidden;
            transition: background-color 0.25s ease, color 0.25s ease;
        }

        h1, h2, h3, .logo-text, .book-title {
            letter-spacing: -0.02em;
        }

        /* Piya Ambient Işık Küreleri */
        .ambient-bg {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .ambient-orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(110px);
            opacity: var(--orb-opacity);
            transition: opacity 0.3s ease;
        }

        .orb-purple {
            width: 460px;
            height: 460px;
            background: #6A1B9A;
            top: -140px;
            left: -120px;
        }

        .orb-fuchsia {
            width: 440px;
            height: 440px;
            background: #D81B60;
            bottom: -150px;
            right: -120px;
        }

        .orb-cyan {
            width: 340px;
            height: 340px;
            background: #38BDF8;
            top: 32%;
            right: -110px;
            opacity: calc(var(--orb-opacity) * 0.65);
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--surface-header);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-bottom: 1px solid var(--border);
            padding: 0.9rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            user-select: none;
        }

        .piya-logo-icon {
            width: 42px;
            height: 42px;
            border-radius: 24%;
            background: #140A26;
            border: 1px solid rgba(186, 130, 255, 0.28);
            box-shadow: 0 6px 20px rgba(106, 27, 154, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .logo-text {
            font-size: 1.45rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            flex-wrap: wrap;
        }

        .welcome-name {
            font-weight: 700;
            font-size: 0.92rem;
            color: var(--text-main);
        }

        .role-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.35rem 0.85rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.18);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.32);
        }

        [data-theme="light"] .role-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
        }

        .role-badge.owner {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
            box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
        }

        .theme-toggle {
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.5rem 0.9rem;
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .theme-toggle:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1220px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem 3rem;
            position: relative;
            z-index: 1;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 470px;
            margin: 2rem auto;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-banner {
            background: var(--grad-banner);
            padding: 1.5rem 1.75rem;
            color: #F8F5FF;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .auth-banner h1 {
            font-size: 1.35rem;
            font-weight: 800;
            margin-bottom: 0.25rem;
        }

        .auth-banner p {
            font-size: 0.86rem;
            color: rgba(248, 245, 255, 0.84);
        }

        .auth-tabs {
            display: flex;
            gap: 0.4rem;
            padding: 0.6rem;
            margin: 1.25rem 1.75rem 0;
            background: var(--surface-inner);
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
        }

        .auth-tab {
            flex: 1;
            padding: 0.65rem 1rem;
            text-align: center;
            font-weight: 700;
            font-size: 0.9rem;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            border-radius: var(--radius-pill);
            background: transparent;
            transition: all 0.2s ease;
        }

        .auth-tab.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.35);
        }

        .auth-body {
            padding: 1.5rem 1.75rem 1.85rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 0.45rem;
            color: var(--text-secondary);
        }

        .form-control {
            width: 100%;
            padding: 0.75rem 0.95rem;
            background: var(--surface-input);
            color: var(--text-main);
            border: 1px solid var(--border);
            border-radius: var(--radius-control);
            font-size: 0.93rem;
            transition: border-color 0.2s ease, box-shadow 0.2s ease;
            outline: none;
        }

        .form-control::placeholder {
            color: var(--text-muted);
        }

        .form-control:focus {
            border-color: var(--border-hover);
            box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.18);
        }

        .form-control:disabled {
            opacity: 0.65;
            cursor: not-allowed;
        }

        select.form-control option {
            background-color: var(--surface-opaque);
            color: var(--text-main);
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.2rem;
        }

        .role-option {
            border: 1.5px solid var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 0.9rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .role-option:hover {
            border-color: var(--border-hover);
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.14);
            box-shadow: 0 0 0 1px rgba(255, 46, 147, 0.25);
        }

        .role-option strong {
            display: block;
            font-size: 0.93rem;
            color: var(--text-main);
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            padding: 0.78rem 1.25rem;
            border-radius: var(--radius-control);
            font-weight: 700;
            font-size: 0.93rem;
            cursor: pointer;
            border: none;
            transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease;
        }

        .btn-primary {
            background: var(--grad-primary);
            color: #FFFFFF;
            width: 100%;
            box-shadow: var(--shadow-btn);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-outline {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.52rem 0.95rem;
            font-size: 0.84rem;
            border-radius: var(--radius-pill);
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
            background: var(--surface-hover);
            transform: translateY(-2px);
        }

        .btn-danger {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border: 1px solid var(--stock-out-border);
            padding: 0.45rem 0.8rem;
            font-size: 0.8rem;
            border-radius: 12px;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: #FFFFFF;
            border-color: var(--danger);
            transform: translateY(-1px);
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 1.75rem;
        }

        .stat-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem 1.6rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            transition: border-color 0.2s ease, transform 0.2s ease;
        }

        .stat-card:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        .stat-card span {
            font-size: 0.83rem;
            color: var(--text-muted);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .stat-card h3 {
            font-size: 1.8rem;
            font-weight: 800;
            margin-top: 0.35rem;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 360px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            padding: 1.6rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            font-weight: 800;
            margin-bottom: 1.25rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
            color: var(--text-main);
        }

        /* --- DÜKKAN FOTOĞRAFLARI YÖNETİM PANELİ --- */
        .shop-photos-panel {
            margin-bottom: 1.75rem;
        }

        .shop-photos-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
            margin-bottom: 1.1rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
        }

        .shop-photos-header h2 {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }

        .photo-limit-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.32rem 0.8rem;
            border-radius: var(--radius-pill);
            background: rgba(56, 189, 248, 0.14);
            color: var(--cyan);
            border: 1px solid rgba(56, 189, 248, 0.3);
        }

        [data-theme="light"] .photo-limit-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
            border-color: rgba(106, 27, 154, 0.22);
        }

        .photo-limit-badge.full {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
        }

        .photo-dropzone {
            border: 1.5px dashed var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 1.25rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            margin-bottom: 1.15rem;
        }

        .photo-dropzone:hover,
        .photo-dropzone.dragover {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.1);
        }

        .photo-dropzone.disabled {
            opacity: 0.55;
            cursor: not-allowed;
        }

        .photo-dropzone strong {
            display: block;
            font-size: 0.94rem;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .photo-dropzone small {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .owner-photos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(145px, 1fr));
            gap: 0.9rem;
        }

        .owner-photo-card {
            position: relative;
            aspect-ratio: 4 / 3;
            border-radius: var(--radius-inner);
            overflow: hidden;
            border: 1px solid var(--border);
            background: var(--surface-inner);
            transition: transform 0.2s ease, border-color 0.2s ease;
        }

        .owner-photo-card:hover {
            transform: translateY(-2px);
            border-color: var(--border-hover);
        }

        .owner-photo-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            cursor: zoom-in;
        }

        .photo-remove-btn {
            position: absolute;
            top: 8px;
            right: 8px;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.22);
            background: rgba(11, 5, 22, 0.82);
            color: #FFFFFF;
            font-size: 0.9rem;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: background 0.18s ease, transform 0.18s ease;
        }

        .photo-remove-btn:hover {
            background: var(--danger);
            transform: scale(1.08);
        }

        /* Kitap Kartındaki Dükkan Fotoğraf Önizleme Şeridi */
        .shop-photos-strip {
            margin-top: 0.65rem;
            padding-top: 0.6rem;
            border-top: 1px dashed var(--border);
        }

        .shop-photos-strip-label {
            font-size: 0.75rem;
            font-weight: 700;
            color: var(--text-secondary);
            margin-bottom: 0.45rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .shop-thumbs-row {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 0.4rem;
        }

        .shop-thumb-btn {
            aspect-ratio: 1 / 1;
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid var(--border);
            padding: 0;
            background: var(--surface-input);
            cursor: zoom-in;
            transition: transform 0.18s ease, border-color 0.18s ease;
        }

        .shop-thumb-btn:hover {
            transform: scale(1.06);
            border-color: var(--pink-neon);
        }

        .shop-thumb-btn img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Galeri (Lightbox) Modalı */
        .gallery-modal {
            position: fixed;
            inset: 0;
            z-index: 999;
            background: rgba(11, 5, 22, 0.86);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
        }

        .gallery-dialog {
            width: 100%;
            max-width: 820px;
            background: var(--surface-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .gallery-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1rem 1.35rem;
            border-bottom: 1px solid var(--border);
            background: var(--surface-inner);
        }

        .gallery-title {
            font-size: 1rem;
            font-weight: 800;
            color: var(--text-main);
        }

        .gallery-counter {
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--text-muted);
            margin-left: 0.5rem;
        }

        .gallery-stage {
            position: relative;
            background: #0B0516;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 320px;
            max-height: 66vh;
            overflow: hidden;
        }

        .gallery-stage img {
            max-width: 100%;
            max-height: 66vh;
            object-fit: contain;
            display: block;
        }

        .gallery-nav-btn {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 42px;
            height: 42px;
            border-radius: 50%;
            border: 1px solid rgba(186, 130, 255, 0.35);
            background: rgba(20, 10, 38, 0.78);
            color: #F8F5FF;
            font-size: 1.2rem;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
        }

        .gallery-nav-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
        }

        .gallery-nav-prev { left: 14px; }
        .gallery-nav-next { right: 14px; }

        .gallery-thumbs {
            display: flex;
            justify-content: center;
            gap: 0.55rem;
            padding: 0.85rem 1rem;
            background: var(--surface-inner);
            border-top: 1px solid var(--border);
            overflow-x: auto;
        }

        .gallery-thumb-item {
            width: 64px;
            height: 48px;
            border-radius: 10px;
            overflow: hidden;
            border: 2px solid transparent;
            padding: 0;
            background: transparent;
            cursor: pointer;
            opacity: 0.65;
            transition: all 0.18s ease;
            flex-shrink: 0;
        }

        .gallery-thumb-item.active,
        .gallery-thumb-item:hover {
            opacity: 1;
            border-color: var(--pink-neon);
        }

        .gallery-thumb-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.95rem 0.8rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.91rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            background: var(--surface-inner);
        }

        th:first-child { border-top-left-radius: 12px; }
        th:last-child { border-top-right-radius: 12px; }

        .table-book-title {
            display: block;
            color: var(--text-main);
            font-weight: 700;
        }

        .table-book-author {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .table-shelf {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 5px;
        }

        .stock-val {
            min-width: 26px;
            text-align: center;
            font-weight: 700;
        }

        .stock-val.in { color: var(--stock-in-text); }
        .stock-val.out { color: var(--stock-out-text); }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            padding: 0.25rem 0.45rem;
            border-radius: 12px;
        }

        .stock-btn {
            border: 1px solid var(--border);
            background: var(--surface-input);
            color: var(--text-main);
            width: 26px;
            height: 26px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.18s ease;
        }

        .stock-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
            color: #FFFFFF;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 0.9rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        .search-bar #searchInput {
            grid-column: 1 / -1;
        }

        .price-range-group {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .price-range-group input {
            min-width: 0;
        }

        .stock-checkbox-label {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.65rem 1rem;
            border-radius: var(--radius-pill);
            background: var(--surface-inner);
            border: 1px solid var(--border);
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-secondary);
            cursor: pointer;
            white-space: nowrap;
            transition: border-color 0.2s ease;
        }

        .stock-checkbox-label:hover {
            border-color: var(--border-hover);
        }

        .stock-checkbox-label input {
            width: 16px;
            height: 16px;
            accent-color: var(--pink-vivid);
        }

        @media (max-width: 850px) {
            header {
                padding: 0.85rem 1rem;
            }
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.35rem;
        }

        .book-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            padding: 1.45rem;
            box-shadow: var(--shadow-card);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
            border-color: var(--border-hover);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.75rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.16);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.26);
        }

        [data-theme="light"] .category-tag {
            background: rgba(106, 27, 154, 0.09);
            color: var(--purple);
        }

        .stock-badge {
            font-size: 0.76rem;
            font-weight: 700;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            border: 1px solid transparent;
        }

        .stock-in {
            background: var(--stock-in-bg);
            color: var(--stock-in-text);
            border-color: var(--stock-in-border);
        }

        .stock-out {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border-color: var(--stock-out-border);
        }

        .book-title {
            font-size: 1.18rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.88rem;
            color: var(--text-secondary);
            margin-bottom: 0.65rem;
        }

        .book-metrics {
            display: flex;
            align-items: center;
            gap: 0.85rem;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 0.9rem;
        }

        .shop-info {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            padding: 0.9rem 1rem;
            margin-bottom: 1.1rem;
            font-size: 0.84rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.3rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.2rem;
            line-height: 1.4;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.85rem;
            border-top: 1px solid var(--border);
        }

        .price-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        .price-tag {
            font-size: 1.4rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem 1.5rem;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .empty-state h3 {
            color: var(--text-main);
            font-size: 1.1rem;
        }

        .alert {
            padding: 0.8rem 1rem;
            border-radius: var(--radius-control);
            font-size: 0.87rem;
            margin-bottom: 1rem;
            font-weight: 600;
            border: 1px solid transparent;
        }

        .alert-error {
            background: var(--alert-err-bg);
            color: var(--alert-err-text);
            border-color: var(--stock-out-border);
        }

        .alert-success {
            background: var(--alert-ok-bg);
            color: var(--alert-ok-text);
            border-color: var(--stock-in-border);
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.55rem;
            margin-top: 0.9rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.62rem 0.8rem;
            border-radius: var(--radius-control);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-fav:hover {
            border-color: var(--border-hover);
            background: rgba(244, 63, 94, 0.14);
            color: var(--pink-neon);
            transform: translateY(-2px);
        }

        .btn-fav.active {
            background: rgba(244, 63, 94, 0.18);
            border-color: rgba(244, 63, 94, 0.48);
            color: var(--pink-neon);
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.62rem 0.85rem;
            border-radius: var(--radius-control);
            border: none;
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 8px 22px rgba(216, 27, 96, 0.32);
            transition: all 0.2s ease;
        }

        .btn-cart:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-cart:disabled {
            background: var(--surface-inner);
            color: var(--text-muted);
            border: 1px solid var(--border);
            box-shadow: none;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.72rem;
            font-weight: 800;
            padding: 0.12rem 0.48rem;
            border-radius: var(--radius-pill);
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-title {
            font-size: 1.55rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            padding: 0.4rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-pill);
            flex-wrap: wrap;
        }

        .profile-tab-btn {
            flex: 1;
            padding: 0.6rem 1rem;
            border-radius: var(--radius-pill);
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .profile-tab-btn.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.34);
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1.05rem 1.15rem;
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            margin-bottom: 0.85rem;
            background: var(--surface-inner);
            flex-wrap: wrap;
            transition: border-color 0.2s ease;
        }

        .profile-item:hover {
            border-color: var(--border-hover);
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.2rem;
        }

        .profile-item-price {
            color: var(--cyan) !important;
            font-weight: 700;
        }

        [data-theme="light"] .profile-item-price {
            color: var(--purple) !important;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1.15rem;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn-confirm {
            background: var(--grad-success);
            color: #FFFFFF;
            width: auto;
            box-shadow: 0 10px 26px rgba(16, 185, 129, 0.34);
        }

        .btn-confirm:hover {
            transform: translateY(-2px);
            box-shadow: 0 14px 30px rgba(6, 182, 212, 0.42);
        }
    </style>
</head>
<body>

    <!-- Piya Arka Plan Atmosferi -->
    <div class="ambient-bg" aria-hidden="true">
        <div class="ambient-orb orb-purple"></div>
        <div class="ambient-orb orb-fuchsia"></div>
        <div class="ambient-orb orb-cyan"></div>
    </div>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            <span class="piya-logo-icon" aria-hidden="true">
                <svg width="26" height="26" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="piyaNeonGrad" x1="4" y1="6" x2="28" y2="26" gradientUnits="userSpaceOnUse">
                            <stop offset="0%" stop-color="#38BDF8"/>
                            <stop offset="50%" stop-color="#A855F7"/>
                            <stop offset="100%" stop-color="#FF2E93"/>
                        </linearGradient>
                        <filter id="piyaGlow" x="-30%" y="-30%" width="160%" height="160%">
                            <feGaussianBlur stdDeviation="2.2" result="blur"/>
                            <feMerge>
                                <feMergeNode in="blur"/>
                                <feMergeNode in="SourceGraphic"/>
                            </feMerge>
                        </filter>
                    </defs>
                    <!-- Dış Neon Tüp -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <!-- İnce Beyaz Işık Çekirdeği -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </span>
            <span class="logo-text">KitapBul</span>
        </div>

        <div class="header-right">
            <div id="userBar" class="user-bar hidden">
                <span id="welcomeText" class="welcome-name"></span>
                <span id="roleBadge" class="role-badge"></span>
                <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
                <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                    👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
                </button>
                <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
            </div>
            <button id="themeToggleBtn" class="theme-toggle" onclick="toggleTheme()" title="Tema Değiştir">
                ☀️ Açık Mod
            </button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-banner">
                <h1>Yerel Kitabevi Rehberi</h1>
                <p>Hangi kitap hangi dükkanda, kaç adet ve ne kadara anında öğrenin.</p>
            </div>

            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.85rem; font-weight:600; color:var(--text-secondary); margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <!-- Dükkan Fotoğrafları Paylaşım Paneli -->
            <div class="panel-card shop-photos-panel">
                <div class="shop-photos-header">
                    <h2>📸 Dükkan Fotoğrafları</h2>
                    <span id="shopPhotoCounter" class="photo-limit-badge">0 / 5 Fotoğraf</span>
                </div>

                <div id="photoAlert" class="alert hidden"></div>

                <input type="file" id="shopPhotoInput" accept="image/*" multiple class="hidden" onchange="handleShopPhotoUpload(event)">

                <div id="photoDropzone" class="photo-dropzone"
                     onclick="triggerShopPhotoInput()"
                     ondragover="handlePhotoDragOver(event)"
                     ondragleave="handlePhotoDragLeave(event)"
                     ondrop="handlePhotoDrop(event)">
                    <strong id="dropzoneTitle">📤 Dükkan fotoğrafı seçmek için tıklayın veya sürükleyip bırakın</strong>
                    <small>Tüm görsel formatları desteklenir (JPG, PNG, WebP, GIF, AVIF, BMP, SVG vb.) • En fazla 5 fotoğraf</small>
                </div>

                <div id="ownerPhotosGrid" class="owner-photos-grid"></div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="shopFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Dükkanlar</option>
                </select>

                <div class="price-range-group">
                    <input type="number" id="minPriceFilter" class="form-control" min="0" step="1" placeholder="Min ₺" oninput="renderUserBooks()">
                    <span style="color:var(--text-muted); font-weight:700;">-</span>
                    <input type="number" id="maxPriceFilter" class="form-control" min="0" step="1" placeholder="Max ₺" oninput="renderUserBooks()">
                </div>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <option value="bestSellers">En Çok Satanlar</option>
                    <option value="mostLiked">En Çok Beğenilenler</option>
                    <option value="newest">En Yeni Eklenenler</option>
                    <option value="priceAsc">Fiyat: En Ucuzdan</option>
                    <option value="priceDesc">Fiyat: En Pahalıdan</option>
                    <option value="stockDesc">Stok: En Çoktan</option>
                    <option value="titleAsc">İsim: A → Z</option>
                    <option value="titleDesc">İsim: Z → A</option>
                </select>

                <label class="stock-checkbox-label">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 class="profile-title">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled>
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <!-- Dükkan Fotoğrafları Galeri (Lightbox) Modalı -->
    <div id="galleryModal" class="gallery-modal hidden" onclick="handleGalleryBackdropClick(event)">
        <div class="gallery-dialog">
            <div class="gallery-top">
                <div>
                    <span id="galleryShopTitle" class="gallery-title">Dükkan Fotoğrafları</span>
                    <span id="galleryCounter" class="gallery-counter">1 / 1</span>
                </div>
                <button class="btn btn-outline" onclick="closeGalleryModal()">✕ Kapat</button>
            </div>
            <div class="gallery-stage">
                <button id="galleryPrevBtn" class="gallery-nav-btn gallery-nav-prev" onclick="stepGallery(-1)" aria-label="Önceki fotoğraf">‹</button>
                <img id="galleryMainImg" src="" alt="Dükkan fotoğrafı">
                <button id="galleryNextBtn" class="gallery-nav-btn gallery-nav-next" onclick="stepGallery(1)" aria-label="Sonraki fotoğraf">›</button>
            </div>
            <div id="galleryThumbs" class="gallery-thumbs"></div>
        </div>
    </div>

    <script>
        // Piya Tema Yönetimi (Varsayılan: Piya Gece Neon Modu)
        function applyTheme(theme) {
            const safeTheme = theme === 'light' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', safeTheme);
            localStorage.setItem('kb_theme', safeTheme);
            const btn = document.getElementById('themeToggleBtn');
            if (btn) {
                btn.textContent = safeTheme === 'dark' ? '☀️ Açık Mod' : '🌙 Gece Neon';
            }
        }

        function toggleTheme() {
            const current = document.documentElement.getAttribute('data-theme') || 'dark';
            applyTheme(current === 'dark' ? 'light' : 'dark');
        }

        // Sabitler ve Durum Değişkenleri
        const MAX_SHOP_PHOTOS = 5;
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';
        let lastShopListSignature = '';

        // Galeri Modal Durumu
        let galleryState = {
            photos: [],
            shopName: '',
            index: 0
        };

        // Uygulama Başlatma
        function initApp() {
            applyTheme(localStorage.getItem('kb_theme') || 'dark');

            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            users.forEach(ensureUserFields);
            books.forEach(ensureBookFields);

            saveData();

            if (storedSession) {
                const parsedSession = JSON.parse(storedSession);
                const matchedUser = users.find(u => u.id === parsedSession.id);
                currentUser = matchedUser || parsedSession;
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
            if (!Array.isArray(user.shopPhotos)) user.shopPhotos = [];
        }

        function ensureBookFields(book) {
            if (typeof book.soldCount !== 'number' || isNaN(book.soldCount)) {
                book.soldCount = 0;
            }
            if (typeof book.createdAt !== 'number' || isNaN(book.createdAt)) {
                const idMatch = String(book.id || '').match(/^b_(\d+)$/);
                book.createdAt = idMatch ? parseInt(idMatch[1], 10) : 0;
            }
        }

        function getBookLikeCount(bookId) {
            return users.reduce((count, u) => {
                return count + (Array.isArray(u.favorites) && u.favorites.includes(bookId) ? 1 : 0);
            }, 0);
        }

        function getShopPhotosByOwner(ownerId, fallbackShopName) {
            let owner = users.find(u => u.id === ownerId);
            if (!owner && fallbackShopName) {
                owner = users.find(u => u.role === 'owner' && u.shopName === fallbackShopName);
            }
            return owner && Array.isArray(owner.shopPhotos) ? owner.shopPhotos : [];
        }

        function saveSessionLight(user) {
            try {
                const { shopPhotos, ...sessionWithoutPhotos } = user;
                localStorage.setItem('kb_session', JSON.stringify(sessionWithoutPhotos));
            } catch (err) {
                localStorage.setItem('kb_session', JSON.stringify({ id: user.id }));
            }
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            const ok = saveData();
            if (!ok) return false;
            saveSessionLight(currentUser);
            updateNavCartBadge();
            return true;
        }

        function saveData() {
            try {
                localStorage.setItem('kb_users', JSON.stringify(users));
                localStorage.setItem('kb_books', JSON.stringify(books));
                return true;
            } catch (err) {
                return false;
            }
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: [],
                shopPhotos: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            saveSessionLight(currentUser);
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            saveSessionLight(currentUser);
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            closeGalleryModal();
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // --- DÜKKAN FOTOĞRAFLARI YÜKLEME, SİLME VE GALERİ ---
        function triggerShopPhotoInput() {
            ensureUserFields(currentUser);
            if (currentUser.shopPhotos.length >= MAX_SHOP_PHOTOS) {
                showAlert('photoAlert', `En fazla ${MAX_SHOP_PHOTOS} adet fotoğraf yükleyebilirsiniz. Yeni eklemek için mevcut bir fotoğrafı silin.`, 'error');
                return;
            }
            document.getElementById('shopPhotoInput').click();
        }

        function handlePhotoDragOver(e) {
            e.preventDefault();
            if (currentUser && currentUser.shopPhotos.length < MAX_SHOP_PHOTOS) {
                document.getElementById('photoDropzone').classList.add('dragover');
            }
        }

        function handlePhotoDragLeave(e) {
            e.preventDefault();
            document.getElementById('photoDropzone').classList.remove('dragover');
        }

        function handlePhotoDrop(e) {
            e.preventDefault();
            document.getElementById('photoDropzone').classList.remove('dragover');
            if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                processSelectedShopPhotos(Array.from(e.dataTransfer.files));
            }
        }

        function handleShopPhotoUpload(e) {
            const files = Array.from(e.target.files || []);
            e.target.value = '';
            if (files.length > 0) {
                processSelectedShopPhotos(files);
            }
        }

        function isSupportedImageFile(file) {
            if (file.type && file.type.startsWith('image/')) return true;
            return /\.(jpe?g|png|gif|webp|avif|bmp|svg|ico|tiff?|heic|heif|jfif|apng)$/i.test(file.name || '');
        }

        function readFileAsDataUrl(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result);
                reader.onerror = () => reject(new Error('Dosya okunamadı.'));
                reader.readAsDataURL(file);
            });
        }

        async function optimizeImageFile(file) {
            const rawDataUrl = await readFileAsDataUrl(file);
            const mime = (file.type || '').toLowerCase();

            // SVG veya animasyonlu GIF dosyalarını bozmadan koru
            if (mime === 'image/svg+xml' || mime === 'image/gif') {
                return rawDataUrl;
            }

            // Raster görselleri tarayıcı hafızasına uygun boyuta optimize et
            return new Promise(resolve => {
                const img = new Image();
                img.onload = () => {
                    try {
                        const maxDim = 960;
                        let { width, height } = img;
                        if (width > maxDim || height > maxDim) {
                            const ratio = Math.min(maxDim / width, maxDim / height);
                            width = Math.round(width * ratio);
                            height = Math.round(height * ratio);
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, width, height);

                        const webp = canvas.toDataURL('image/webp', 0.78);
                        if (webp.startsWith('data:image/webp')) {
                            resolve(webp.length < rawDataUrl.length ? webp : rawDataUrl);
                        } else {
                            const jpeg = canvas.toDataURL('image/jpeg', 0.8);
                            resolve(jpeg.length < rawDataUrl.length ? jpeg : rawDataUrl);
                        }
                    } catch (err) {
                        resolve(rawDataUrl);
                    }
                };
                img.onerror = () => resolve(rawDataUrl);
                img.src = rawDataUrl;
            });
        }

        async function processSelectedShopPhotos(files) {
            ensureUserFields(currentUser);
            const remaining = MAX_SHOP_PHOTOS - currentUser.shopPhotos.length;

            if (remaining <= 0) {
                showAlert('photoAlert', `En fazla ${MAX_SHOP_PHOTOS} adet fotoğraf yükleyebilirsiniz.`, 'error');
                return;
            }

            const imageFiles = files.filter(isSupportedImageFile);
            if (imageFiles.length === 0) {
                showAlert('photoAlert', 'Lütfen geçerli bir görsel dosyası seçin.', 'error');
                return;
            }

            const filesToProcess = imageFiles.slice(0, remaining);
            const skippedByLimit = imageFiles.length > remaining;
            const backupPhotos = [...currentUser.shopPhotos];
            let addedCount = 0;

            for (const file of filesToProcess) {
                try {
                    const dataUrl = await optimizeImageFile(file);
                    currentUser.shopPhotos.push({
                        id: 'ph_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
                        name: file.name || 'Dükkan Fotoğrafı',
                        dataUrl
                    });
                    addedCount++;
                } catch (err) {
                    // Okunamayan dosyayı atla
                }
            }

            if (addedCount === 0) {
                showAlert('photoAlert', 'Fotoğraf yüklenirken bir sorun oluştu.', 'error');
                return;
            }

            const saved = syncCurrentUser();
            if (!saved) {
                currentUser.shopPhotos = backupPhotos;
                syncCurrentUser();
                showAlert('photoAlert', 'Tarayıcı depolama alanı doldu. Daha küçük boyutlu görseller seçip tekrar deneyin.', 'error');
                renderOwnerShopPhotos();
                return;
            }

            renderOwnerShopPhotos();
            if (skippedByLimit) {
                showAlert('photoAlert', `${addedCount} fotoğraf eklendi. En fazla ${MAX_SHOP_PHOTOS} fotoğraf sınırına ulaşıldı.`, 'success');
            } else {
                showAlert('photoAlert', `${addedCount} dükkan fotoğrafı başarıyla paylaşıldı!`, 'success');
            }
        }

        function deleteShopPhoto(photoId) {
            ensureUserFields(currentUser);
            currentUser.shopPhotos = currentUser.shopPhotos.filter(p => p.id !== photoId);
            syncCurrentUser();
            renderOwnerShopPhotos();
            showAlert('photoAlert', 'Fotoğraf kaldırıldı.', 'success');
        }

        function renderOwnerShopPhotos() {
            ensureUserFields(currentUser);
            const photos = currentUser.shopPhotos;
            const count = photos.length;
            const isFull = count >= MAX_SHOP_PHOTOS;

            const counterEl = document.getElementById('shopPhotoCounter');
            counterEl.textContent = `${count} / ${MAX_SHOP_PHOTOS} Fotoğraf`;
            counterEl.classList.toggle('full', isFull);

            const dropzone = document.getElementById('photoDropzone');
            dropzone.classList.toggle('disabled', isFull);
            document.getElementById('dropzoneTitle').textContent = isFull
                ? '✅ 5 fotoğraf sınırına ulaşıldı (Yeni eklemek için mevcut bir fotoğrafı silin)'
                : '📤 Dükkan fotoğrafı seçmek için tıklayın veya sürükleyip bırakın';

            const grid = document.getElementById('ownerPhotosGrid');
            if (count === 0) {
                grid.innerHTML = `<div style="grid-column:1 / -1; text-align:center; padding:0.75rem; font-size:0.85rem; color:var(--text-muted);">Henüz dükkan fotoğrafı eklemediniz. Eklediğiniz fotoğraflar kitap kartlarınızda kullanıcılara görünür.</div>`;
                return;
            }

            grid.innerHTML = photos.map((photo, idx) => `
                <div class="owner-photo-card">
                    <img src="${photo.dataUrl}" alt="${escapeHtml(photo.name)}" onclick="openShopGallery('${currentUser.id}', ${idx})">
                    <button class="photo-remove-btn" title="Fotoğrafı Sil" onclick="deleteShopPhoto('${photo.id}')">×</button>
                </div>
            `).join('');
        }

        function openShopGallery(ownerId, startIndex) {
            const owner = users.find(u => u.id === ownerId);
            const photos = owner && Array.isArray(owner.shopPhotos) ? owner.shopPhotos : [];
            if (photos.length === 0) return;

            galleryState = {
                photos,
                shopName: owner.shopName || 'Dükkan Fotoğrafları',
                index: Math.max(0, Math.min(startIndex || 0, photos.length - 1))
            };

            document.getElementById('galleryModal').classList.remove('hidden');
            renderGalleryModal();
        }

        function renderGalleryModal() {
            const { photos, shopName, index } = galleryState;
            if (!photos.length) return;

            document.getElementById('galleryShopTitle').textContent = `🏪 ${shopName}`;
            document.getElementById('galleryCounter').textContent = `${index + 1} / ${photos.length}`;

            const mainImg = document.getElementById('galleryMainImg');
            mainImg.src = photos[index].dataUrl;
            mainImg.alt = `${shopName} - Fotoğraf ${index + 1}`;

            const showNav = photos.length > 1;
            document.getElementById('galleryPrevBtn').classList.toggle('hidden', !showNav);
            document.getElementById('galleryNextBtn').classList.toggle('hidden', !showNav);

            document.getElementById('galleryThumbs').innerHTML = photos.map((photo, i) => `
                <button class="gallery-thumb-item ${i === index ? 'active' : ''}" onclick="setGalleryIndex(${i})">
                    <img src="${photo.dataUrl}" alt="Önizleme ${i + 1}">
                </button>
            `).join('');
        }

        function stepGallery(delta) {
            const total = galleryState.photos.length;
            if (total <= 1) return;
            galleryState.index = (galleryState.index + delta + total) % total;
            renderGalleryModal();
        }

        function setGalleryIndex(idx) {
            galleryState.index = idx;
            renderGalleryModal();
        }

        function closeGalleryModal() {
            const modal = document.getElementById('galleryModal');
            if (modal) modal.classList.add('hidden');
        }

        function handleGalleryBackdropClick(e) {
            if (e.target.id === 'galleryModal') {
                closeGalleryModal();
            }
        }

        document.addEventListener('keydown', (e) => {
            const modal = document.getElementById('galleryModal');
            if (!modal || modal.classList.contains('hidden')) return;
            if (e.key === 'Escape') closeGalleryModal();
            if (e.key === 'ArrowLeft') stepGallery(-1);
            if (e.key === 'ArrowRight') stepGallery(1);
        });

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';
            const now = Date.now();

            const newBook = {
                id: 'b_' + now,
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf,
                soldCount: 0,
                createdAt: now
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            renderOwnerShopPhotos();

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:var(--text-muted);">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong class="table-book-title">${escapeHtml(book.title)}</strong>
                        <span class="table-book-author">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div class="table-shelf">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span class="stock-val ${book.stock > 0 ? 'in' : 'out'}">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:98px; padding:0.4rem 0.6rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Dükkan Seçimi Filtresini Güncelle
        function populateShopFilter() {
            const shopSelect = document.getElementById('shopFilter');
            if (!shopSelect) return;

            const shopSet = new Set();
            users.forEach(u => {
                if (u.role === 'owner' && u.shopName) shopSet.add(u.shopName);
            });
            books.forEach(b => {
                if (b.shopName) shopSet.add(b.shopName);
            });

            const sortedShops = Array.from(shopSet).sort((a, b) => a.localeCompare(b, 'tr'));
            const signature = sortedShops.join('|');
            if (signature === lastShopListSignature) return;

            lastShopListSignature = signature;
            const currentVal = shopSelect.value;

            shopSelect.innerHTML = `<option value="all">Tüm Dükkanlar</option>` +
                sortedShops.map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`).join('');

            shopSelect.value = sortedShops.includes(currentVal) ? currentVal : 'all';
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            populateShopFilter();

            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const selectedShop = document.getElementById('shopFilter').value;
            const minPriceVal = document.getElementById('minPriceFilter').value;
            const maxPriceVal = document.getElementById('maxPriceFilter').value;
            const minPrice = minPriceVal !== '' ? parseFloat(minPriceVal) : null;
            const maxPrice = maxPriceVal !== '' ? parseFloat(maxPriceVal) : null;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                ensureBookFields(b);
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesShop = selectedShop === 'all' || b.shopName === selectedShop;
                const matchesMinPrice = minPrice === null || isNaN(minPrice) || b.price >= minPrice;
                const matchesMaxPrice = maxPrice === null || isNaN(maxPrice) || b.price <= maxPrice;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesShop && matchesMinPrice && matchesMaxPrice && matchesStock;
            });

            if (sort === 'bestSellers') {
                filtered.sort((a, b) => (b.soldCount - a.soldCount) || (getBookLikeCount(b.id) - getBookLikeCount(a.id)));
            } else if (sort === 'mostLiked') {
                filtered.sort((a, b) => (getBookLikeCount(b.id) - getBookLikeCount(a.id)) || (b.soldCount - a.soldCount));
            } else if (sort === 'newest') {
                filtered.sort((a, b) => b.createdAt - a.createdAt);
            } else if (sort === 'priceAsc') {
                filtered.sort((a, b) => a.price - b.price);
            } else if (sort === 'priceDesc') {
                filtered.sort((a, b) => b.price - a.price);
            } else if (sort === 'stockDesc') {
                filtered.sort((a, b) => b.stock - a.stock);
            } else if (sort === 'titleAsc') {
                filtered.sort((a, b) => a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'titleDesc') {
                filtered.sort((a, b) => b.title.localeCompare(a.title, 'tr'));
            }

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const likeCount = getBookLikeCount(book.id);
                const soldCount = book.soldCount || 0;
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;
                const shopPhotos = getShopPhotosByOwner(book.ownerId, book.shopName);

                const shopPhotosHtml = shopPhotos.length > 0 ? `
                    <div class="shop-photos-strip">
                        <div class="shop-photos-strip-label">
                            <span>📸 Dükkan Fotoğrafları (${shopPhotos.length})</span>
                            <span style="color:var(--cyan); font-size:0.72rem;">Büyütmek için tıkla</span>
                        </div>
                        <div class="shop-thumbs-row">
                            ${shopPhotos.slice(0, MAX_SHOP_PHOTOS).map((photo, idx) => `
                                <button type="button" class="shop-thumb-btn" onclick="openShopGallery('${book.ownerId}', ${idx})" title="Dükkan fotoğrafını büyüt">
                                    <img src="${photo.dataUrl}" alt="${escapeHtml(book.shopName)} fotoğraf ${idx + 1}">
                                </button>
                            `).join('')}
                        </div>
                    </div>
                ` : '';

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>
                        <div class="book-metrics">
                            <span>🔥 ${soldCount} Satış</span>
                            <span>❤️ ${likeCount} Beğeni</span>
                        </div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                            ${shopPhotosHtml}
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span class="price-label">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                ensureBookFields(book);
                book.stock = Math.max(0, book.stock - item.qty);
                book.soldCount += item.qty;
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span class="profile-item-price">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.55rem; flex-wrap:wrap;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-confirm" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span class="profile-item-price">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>
Her kitap için ayrıca kapak fotoğrafı yükleme özelliği de ekleyelim mi?

YZ SORDUĞUM: siteye yeni sıralama özellikleri ekle

VERDİĞİ CEVAP: Mevcut tüm tasarım ve özellikler korunarak sıralama menüsüne gerçek verilerle çalışan 8 yeni sıralama seçeneği eklendi ve menü gruplanarak düzenlendi:

En Popüler (Satış + Beğeni + Sepet): Satış, beğeni ve sepet etkileşimlerinden oluşan ağırlıklı puana göre sıralar.

En Çok Sepete Eklenenler: Tüm kullanıcıların sepetlerindeki toplam adede göre sıralar (kartlarda 🛒 Sepette sayacıyla birlikte görünür).

En Eski Eklenenler: Eklenme tarihine göre eskiden yeniye sıralar.

Stok: Tükenmek Üzere (En Azdan): Stokta olan kitapları en az adetten başlayarak öne alır, tükenenleri sona bırakır.

Yazar: A → Z ve Yazar: Z → A: Türkçe alfabetik sıralama yapar.

Dükkan: A → Z ve Kategori: A → Z: Dükkan veya kategori adına göre Türkçe alfabetik gruplar.

Fotoğraflı Dükkanlar Önce: Dükkan fotoğrafı paylaşan işletmelerin kitaplarını fotoğraf sayısına göre üstte gösterir.
<!DOCTYPE html>
<html lang="tr" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitapBul | Yerel Kitabevi Rehberi</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root,
        [data-theme="dark"] {
            color-scheme: dark;
            --bg-main: #140A26;
            --bg-deep: #0B0516;
            --surface-card: rgba(30, 16, 56, 0.74);
            --surface-opaque: #1D1036;
            --surface-inner: rgba(18, 9, 36, 0.68);
            --surface-input: rgba(14, 7, 28, 0.78);
            --surface-header: rgba(20, 10, 38, 0.78);
            --surface-hover: rgba(168, 85, 247, 0.14);

            --border: rgba(186, 130, 255, 0.18);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #F8F5FF;
            --text-secondary: #C6B8E2;
            --text-muted: #8F7EB3;

            --purple-deep: #4A148C;
            --purple: #6A1B9A;
            --purple-bright: #A855F7;
            --pink-deep: #880E4F;
            --pink: #D81B60;
            --pink-vivid: #E91E63;
            --pink-neon: #FF2E93;
            --cyan: #38BDF8;
            --gold-start: #FFB300;
            --gold-end: #F59E0B;
            --gold-text: #1A0B2E;
            --success: #10B981;
            --danger: #F43F5E;

            --grad-primary: linear-gradient(135deg, #6A1B9A 0%, #D81B60 55%, #FF2E93 100%);
            --grad-neon: linear-gradient(95deg, #38BDF8 0%, #A855F7 48%, #FF2E93 100%);
            --grad-banner: linear-gradient(135deg, #4A148C, #880E4F);
            --grad-success: linear-gradient(135deg, #059669 0%, #10B981 55%, #06B6D4 100%);
            --grad-gold: linear-gradient(135deg, #FFB300, #F59E0B);

            --radius-card: 24px;
            --radius-control: 15px;
            --radius-inner: 16px;
            --radius-pill: 999px;

            --shadow-card: 0 20px 50px rgba(7, 2, 18, 0.45);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.42);
            --shadow-btn-hover: 0 14px 34px rgba(255, 46, 147, 0.52);

            --stock-in-bg: rgba(16, 185, 129, 0.16);
            --stock-in-text: #34D399;
            --stock-in-border: rgba(16, 185, 129, 0.35);
            --stock-out-bg: rgba(244, 63, 94, 0.16);
            --stock-out-text: #FDA4AF;
            --stock-out-border: rgba(244, 63, 94, 0.35);

            --alert-err-bg: rgba(244, 63, 94, 0.16);
            --alert-err-text: #FDA4AF;
            --alert-ok-bg: rgba(16, 185, 129, 0.16);
            --alert-ok-text: #6EE7B7;

            --orb-opacity: 0.42;
        }

        [data-theme="light"] {
            color-scheme: light;
            --bg-main: #F9F7FC;
            --bg-deep: #F1ECF9;
            --surface-card: rgba(255, 255, 255, 0.92);
            --surface-opaque: #FFFFFF;
            --surface-inner: #F6F2FC;
            --surface-input: #FFFFFF;
            --surface-header: rgba(255, 255, 255, 0.86);
            --surface-hover: rgba(106, 27, 154, 0.07);

            --border: rgba(106, 27, 154, 0.14);
            --border-hover: rgba(236, 72, 153, 0.48);

            --text-main: #1E1035;
            --text-secondary: #534173;
            --text-muted: #7C6A9C;

            --shadow-card: 0 16px 42px rgba(74, 20, 140, 0.09);
            --shadow-btn: 0 10px 28px rgba(216, 27, 96, 0.32);
            --shadow-btn-hover: 0 14px 32px rgba(216, 27, 96, 0.44);

            --stock-in-bg: rgba(16, 185, 129, 0.13);
            --stock-in-text: #047857;
            --stock-in-border: rgba(16, 185, 129, 0.28);
            --stock-out-bg: rgba(244, 63, 94, 0.12);
            --stock-out-text: #BE123C;
            --stock-out-border: rgba(244, 63, 94, 0.28);

            --alert-err-bg: rgba(244, 63, 94, 0.12);
            --alert-err-text: #BE123C;
            --alert-ok-bg: rgba(16, 185, 129, 0.13);
            --alert-ok-text: #047857;

            --orb-opacity: 0.18;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
        }

        body {
            background: radial-gradient(circle at top center, var(--bg-main) 0%, var(--bg-deep) 100%);
            background-color: var(--bg-main);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-x: hidden;
            transition: background-color 0.25s ease, color 0.25s ease;
        }

        h1, h2, h3, .logo-text, .book-title {
            letter-spacing: -0.02em;
        }

        /* Piya Ambient Işık Küreleri */
        .ambient-bg {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .ambient-orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(110px);
            opacity: var(--orb-opacity);
            transition: opacity 0.3s ease;
        }

        .orb-purple {
            width: 460px;
            height: 460px;
            background: #6A1B9A;
            top: -140px;
            left: -120px;
        }

        .orb-fuchsia {
            width: 440px;
            height: 440px;
            background: #D81B60;
            bottom: -150px;
            right: -120px;
        }

        .orb-cyan {
            width: 340px;
            height: 340px;
            background: #38BDF8;
            top: 32%;
            right: -110px;
            opacity: calc(var(--orb-opacity) * 0.65);
        }

        /* Üst Menü (Navbar) */
        header {
            background: var(--surface-header);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-bottom: 1px solid var(--border);
            padding: 0.9rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            user-select: none;
        }

        .piya-logo-icon {
            width: 42px;
            height: 42px;
            border-radius: 24%;
            background: #140A26;
            border: 1px solid rgba(186, 130, 255, 0.28);
            box-shadow: 0 6px 20px rgba(106, 27, 154, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .logo-text {
            font-size: 1.45rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .user-bar {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            flex-wrap: wrap;
        }

        .welcome-name {
            font-weight: 700;
            font-size: 0.92rem;
            color: var(--text-main);
        }

        .role-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.35rem 0.85rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.18);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.32);
        }

        [data-theme="light"] .role-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
        }

        .role-badge.owner {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
            box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
        }

        .theme-toggle {
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.5rem 0.9rem;
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .theme-toggle:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        /* Ana Kapsayıcı */
        main {
            flex: 1;
            max-width: 1220px;
            width: 100%;
            margin: 0 auto;
            padding: 2rem 1.25rem 3rem;
            position: relative;
            z-index: 1;
        }

        .hidden {
            display: none !important;
        }

        /* Giriş / Kayıt Kartı */
        .auth-wrapper {
            max-width: 470px;
            margin: 2rem auto;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            border: 1px solid var(--border);
            overflow: hidden;
        }

        .auth-banner {
            background: var(--grad-banner);
            padding: 1.5rem 1.75rem;
            color: #F8F5FF;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .auth-banner h1 {
            font-size: 1.35rem;
            font-weight: 800;
            margin-bottom: 0.25rem;
        }

        .auth-banner p {
            font-size: 0.86rem;
            color: rgba(248, 245, 255, 0.84);
        }

        .auth-tabs {
            display: flex;
            gap: 0.4rem;
            padding: 0.6rem;
            margin: 1.25rem 1.75rem 0;
            background: var(--surface-inner);
            border-radius: var(--radius-pill);
            border: 1px solid var(--border);
        }

        .auth-tab {
            flex: 1;
            padding: 0.65rem 1rem;
            text-align: center;
            font-weight: 700;
            font-size: 0.9rem;
            cursor: pointer;
            color: var(--text-muted);
            border: none;
            border-radius: var(--radius-pill);
            background: transparent;
            transition: all 0.2s ease;
        }

        .auth-tab.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.35);
        }

        .auth-body {
            padding: 1.5rem 1.75rem 1.85rem;
        }

        .form-group {
            margin-bottom: 1.15rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 0.45rem;
            color: var(--text-secondary);
        }

        .form-control {
            width: 100%;
            padding: 0.75rem 0.95rem;
            background: var(--surface-input);
            color: var(--text-main);
            border: 1px solid var(--border);
            border-radius: var(--radius-control);
            font-size: 0.93rem;
            transition: border-color 0.2s ease, box-shadow 0.2s ease;
            outline: none;
        }

        .form-control::placeholder {
            color: var(--text-muted);
        }

        .form-control:focus {
            border-color: var(--border-hover);
            box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.18);
        }

        .form-control:disabled {
            opacity: 0.65;
            cursor: not-allowed;
        }

        select.form-control option,
        select.form-control optgroup {
            background-color: var(--surface-opaque);
            color: var(--text-main);
        }

        select.form-control optgroup {
            color: var(--text-muted);
            font-weight: 700;
        }

        .role-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
            margin-bottom: 1.2rem;
        }

        .role-option {
            border: 1.5px solid var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 0.9rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .role-option:hover {
            border-color: var(--border-hover);
        }

        .role-option input {
            display: none;
        }

        .role-option.selected {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.14);
            box-shadow: 0 0 0 1px rgba(255, 46, 147, 0.25);
        }

        .role-option strong {
            display: block;
            font-size: 0.93rem;
            color: var(--text-main);
            margin-bottom: 0.2rem;
        }

        .role-option small {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Butonlar */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            padding: 0.78rem 1.25rem;
            border-radius: var(--radius-control);
            font-weight: 700;
            font-size: 0.93rem;
            cursor: pointer;
            border: none;
            transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease;
        }

        .btn-primary {
            background: var(--grad-primary);
            color: #FFFFFF;
            width: 100%;
            box-shadow: var(--shadow-btn);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-outline {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.52rem 0.95rem;
            font-size: 0.84rem;
            border-radius: var(--radius-pill);
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
            background: var(--surface-hover);
            transform: translateY(-2px);
        }

        .btn-danger {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border: 1px solid var(--stock-out-border);
            padding: 0.45rem 0.8rem;
            font-size: 0.8rem;
            border-radius: 12px;
        }

        .btn-danger:hover {
            background: var(--danger);
            color: #FFFFFF;
            border-color: var(--danger);
            transform: translateY(-1px);
        }

        /* İstatistik ve Özet Kartları */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 1.75rem;
        }

        .stat-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem 1.6rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            transition: border-color 0.2s ease, transform 0.2s ease;
        }

        .stat-card:hover {
            border-color: var(--border-hover);
            transform: translateY(-2px);
        }

        .stat-card span {
            font-size: 0.83rem;
            color: var(--text-muted);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .stat-card h3 {
            font-size: 1.8rem;
            font-weight: 800;
            margin-top: 0.35rem;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* Dükkan Sahibi Düzeni */
        .owner-layout {
            display: grid;
            grid-template-columns: 360px 1fr;
            gap: 1.75rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .owner-layout {
                grid-template-columns: 1fr;
            }
        }

        .panel-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            padding: 1.6rem;
        }

        .panel-card h2 {
            font-size: 1.15rem;
            font-weight: 800;
            margin-bottom: 1.25rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
            color: var(--text-main);
        }

        /* --- DÜKKAN FOTOĞRAFLARI YÖNETİM PANELİ --- */
        .shop-photos-panel {
            margin-bottom: 1.75rem;
        }

        .shop-photos-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
            margin-bottom: 1.1rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border);
        }

        .shop-photos-header h2 {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }

        .photo-limit-badge {
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.32rem 0.8rem;
            border-radius: var(--radius-pill);
            background: rgba(56, 189, 248, 0.14);
            color: var(--cyan);
            border: 1px solid rgba(56, 189, 248, 0.3);
        }

        [data-theme="light"] .photo-limit-badge {
            background: rgba(106, 27, 154, 0.1);
            color: var(--purple);
            border-color: rgba(106, 27, 154, 0.22);
        }

        .photo-limit-badge.full {
            background: var(--grad-gold);
            color: var(--gold-text);
            border: none;
        }

        .photo-dropzone {
            border: 1.5px dashed var(--border);
            background: var(--surface-inner);
            border-radius: var(--radius-inner);
            padding: 1.25rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            margin-bottom: 1.15rem;
        }

        .photo-dropzone:hover,
        .photo-dropzone.dragover {
            border-color: var(--pink-neon);
            background: rgba(216, 27, 96, 0.1);
        }

        .photo-dropzone.disabled {
            opacity: 0.55;
            cursor: not-allowed;
        }

        .photo-dropzone strong {
            display: block;
            font-size: 0.94rem;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .photo-dropzone small {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .owner-photos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(145px, 1fr));
            gap: 0.9rem;
        }

        .owner-photo-card {
            position: relative;
            aspect-ratio: 4 / 3;
            border-radius: var(--radius-inner);
            overflow: hidden;
            border: 1px solid var(--border);
            background: var(--surface-inner);
            transition: transform 0.2s ease, border-color 0.2s ease;
        }

        .owner-photo-card:hover {
            transform: translateY(-2px);
            border-color: var(--border-hover);
        }

        .owner-photo-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            cursor: zoom-in;
        }

        .photo-remove-btn {
            position: absolute;
            top: 8px;
            right: 8px;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.22);
            background: rgba(11, 5, 22, 0.82);
            color: #FFFFFF;
            font-size: 0.9rem;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: background 0.18s ease, transform 0.18s ease;
        }

        .photo-remove-btn:hover {
            background: var(--danger);
            transform: scale(1.08);
        }

        /* Kitap Kartındaki Dükkan Fotoğraf Önizleme Şeridi */
        .shop-photos-strip {
            margin-top: 0.65rem;
            padding-top: 0.6rem;
            border-top: 1px dashed var(--border);
        }

        .shop-photos-strip-label {
            font-size: 0.75rem;
            font-weight: 700;
            color: var(--text-secondary);
            margin-bottom: 0.45rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .shop-thumbs-row {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 0.4rem;
        }

        .shop-thumb-btn {
            aspect-ratio: 1 / 1;
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid var(--border);
            padding: 0;
            background: var(--surface-input);
            cursor: zoom-in;
            transition: transform 0.18s ease, border-color 0.18s ease;
        }

        .shop-thumb-btn:hover {
            transform: scale(1.06);
            border-color: var(--pink-neon);
        }

        .shop-thumb-btn img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Galeri (Lightbox) Modalı */
        .gallery-modal {
            position: fixed;
            inset: 0;
            z-index: 999;
            background: rgba(11, 5, 22, 0.86);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
        }

        .gallery-dialog {
            width: 100%;
            max-width: 820px;
            background: var(--surface-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            box-shadow: var(--shadow-card);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .gallery-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1rem 1.35rem;
            border-bottom: 1px solid var(--border);
            background: var(--surface-inner);
        }

        .gallery-title {
            font-size: 1rem;
            font-weight: 800;
            color: var(--text-main);
        }

        .gallery-counter {
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--text-muted);
            margin-left: 0.5rem;
        }

        .gallery-stage {
            position: relative;
            background: #0B0516;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 320px;
            max-height: 66vh;
            overflow: hidden;
        }

        .gallery-stage img {
            max-width: 100%;
            max-height: 66vh;
            object-fit: contain;
            display: block;
        }

        .gallery-nav-btn {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 42px;
            height: 42px;
            border-radius: 50%;
            border: 1px solid rgba(186, 130, 255, 0.35);
            background: rgba(20, 10, 38, 0.78);
            color: #F8F5FF;
            font-size: 1.2rem;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
        }

        .gallery-nav-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
        }

        .gallery-nav-prev { left: 14px; }
        .gallery-nav-next { right: 14px; }

        .gallery-thumbs {
            display: flex;
            justify-content: center;
            gap: 0.55rem;
            padding: 0.85rem 1rem;
            background: var(--surface-inner);
            border-top: 1px solid var(--border);
            overflow-x: auto;
        }

        .gallery-thumb-item {
            width: 64px;
            height: 48px;
            border-radius: 10px;
            overflow: hidden;
            border: 2px solid transparent;
            padding: 0;
            background: transparent;
            cursor: pointer;
            opacity: 0.65;
            transition: all 0.18s ease;
            flex-shrink: 0;
        }

        .gallery-thumb-item.active,
        .gallery-thumb-item:hover {
            opacity: 1;
            border-color: var(--pink-neon);
        }

        .gallery-thumb-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Tablo Tasarımı */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 0.95rem 0.8rem;
            border-bottom: 1px solid var(--border);
            font-size: 0.91rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            background: var(--surface-inner);
        }

        th:first-child { border-top-left-radius: 12px; }
        th:last-child { border-top-right-radius: 12px; }

        .table-book-title {
            display: block;
            color: var(--text-main);
            font-weight: 700;
        }

        .table-book-author {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .table-shelf {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 5px;
        }

        .stock-val {
            min-width: 26px;
            text-align: center;
            font-weight: 700;
        }

        .stock-val.in { color: var(--stock-in-text); }
        .stock-val.out { color: var(--stock-out-text); }

        .stock-control {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            padding: 0.25rem 0.45rem;
            border-radius: 12px;
        }

        .stock-btn {
            border: 1px solid var(--border);
            background: var(--surface-input);
            color: var(--text-main);
            width: 26px;
            height: 26px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.18s ease;
        }

        .stock-btn:hover {
            background: var(--grad-primary);
            border-color: transparent;
            color: #FFFFFF;
        }

        /* Kullanıcı Arama ve Filtre Çubuğu */
        .search-bar {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            padding: 1.35rem;
            border-radius: var(--radius-card);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-card);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 0.9rem;
            align-items: center;
            margin-bottom: 1.75rem;
        }

        .search-bar #searchInput {
            grid-column: 1 / -1;
        }

        .price-range-group {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .price-range-group input {
            min-width: 0;
        }

        .stock-checkbox-label {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.65rem 1rem;
            border-radius: var(--radius-pill);
            background: var(--surface-inner);
            border: 1px solid var(--border);
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-secondary);
            cursor: pointer;
            white-space: nowrap;
            transition: border-color 0.2s ease;
        }

        .stock-checkbox-label:hover {
            border-color: var(--border-hover);
        }

        .stock-checkbox-label input {
            width: 16px;
            height: 16px;
            accent-color: var(--pink-vivid);
        }

        @media (max-width: 850px) {
            header {
                padding: 0.85rem 1rem;
            }
            .search-bar {
                grid-template-columns: 1fr;
            }
        }

        /* Kitap Kartları Grid */
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.35rem;
        }

        .book-card {
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid var(--border);
            border-radius: var(--radius-card);
            padding: 1.45rem;
            box-shadow: var(--shadow-card);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }

        .book-card:hover {
            transform: translateY(-3px);
            border-color: var(--border-hover);
        }

        .book-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.75rem;
        }

        .category-tag {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            background: rgba(168, 85, 247, 0.16);
            color: var(--purple-bright);
            border: 1px solid rgba(168, 85, 247, 0.26);
        }

        [data-theme="light"] .category-tag {
            background: rgba(106, 27, 154, 0.09);
            color: var(--purple);
        }

        .stock-badge {
            font-size: 0.76rem;
            font-weight: 700;
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-pill);
            border: 1px solid transparent;
        }

        .stock-in {
            background: var(--stock-in-bg);
            color: var(--stock-in-text);
            border-color: var(--stock-in-border);
        }

        .stock-out {
            background: var(--stock-out-bg);
            color: var(--stock-out-text);
            border-color: var(--stock-out-border);
        }

        .book-title {
            font-size: 1.18rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 0.25rem;
        }

        .book-author {
            font-size: 0.88rem;
            color: var(--text-secondary);
            margin-bottom: 0.65rem;
        }

        .book-metrics {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 0.75rem;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 0.9rem;
        }

        .shop-info {
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            padding: 0.9rem 1rem;
            margin-bottom: 1.1rem;
            font-size: 0.84rem;
        }

        .shop-info strong {
            display: block;
            color: var(--text-main);
            font-size: 0.92rem;
            margin-bottom: 0.3rem;
        }

        .shop-info p {
            color: var(--text-muted);
            margin-bottom: 0.2rem;
            line-height: 1.4;
        }

        .book-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 0.85rem;
            border-top: 1px solid var(--border);
        }

        .price-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        .price-tag {
            font-size: 1.4rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem 1.5rem;
            background: var(--surface-card);
            backdrop-filter: blur(22px);
            border-radius: var(--radius-card);
            border: 1px dashed var(--border);
            color: var(--text-muted);
        }

        .empty-state h3 {
            color: var(--text-main);
            font-size: 1.1rem;
        }

        .alert {
            padding: 0.8rem 1rem;
            border-radius: var(--radius-control);
            font-size: 0.87rem;
            margin-bottom: 1rem;
            font-weight: 600;
            border: 1px solid transparent;
        }

        .alert-error {
            background: var(--alert-err-bg);
            color: var(--alert-err-text);
            border-color: var(--stock-out-border);
        }

        .alert-success {
            background: var(--alert-ok-bg);
            color: var(--alert-ok-text);
            border-color: var(--stock-in-border);
        }

        /* --- PROFİL, BEĞENİ VE SEPET STİLLERİ --- */
        .book-actions {
            display: flex;
            gap: 0.55rem;
            margin-top: 0.9rem;
        }

        .btn-fav {
            flex: 1;
            padding: 0.62rem 0.8rem;
            border-radius: var(--radius-control);
            border: 1px solid var(--border);
            background: var(--surface-inner);
            color: var(--text-main);
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-fav:hover {
            border-color: var(--border-hover);
            background: rgba(244, 63, 94, 0.14);
            color: var(--pink-neon);
            transform: translateY(-2px);
        }

        .btn-fav.active {
            background: rgba(244, 63, 94, 0.18);
            border-color: rgba(244, 63, 94, 0.48);
            color: var(--pink-neon);
        }

        .btn-cart {
            flex: 1.3;
            padding: 0.62rem 0.85rem;
            border-radius: var(--radius-control);
            border: none;
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.82rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 8px 22px rgba(216, 27, 96, 0.32);
            transition: all 0.2s ease;
        }

        .btn-cart:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: var(--shadow-btn-hover);
        }

        .btn-cart:disabled {
            background: var(--surface-inner);
            color: var(--text-muted);
            border: 1px solid var(--border);
            box-shadow: none;
            cursor: not-allowed;
        }

        .cart-count-pill {
            background: var(--grad-primary);
            color: #FFFFFF;
            font-size: 0.72rem;
            font-weight: 800;
            padding: 0.12rem 0.48rem;
            border-radius: var(--radius-pill);
        }

        .profile-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .profile-title {
            font-size: 1.55rem;
            font-weight: 800;
            background: var(--grad-neon);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .profile-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
            padding: 0.4rem;
            background: var(--surface-inner);
            border: 1px solid var(--border);
            border-radius: var(--radius-pill);
            flex-wrap: wrap;
        }

        .profile-tab-btn {
            flex: 1;
            padding: 0.6rem 1rem;
            border-radius: var(--radius-pill);
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .profile-tab-btn.active {
            background: var(--grad-primary);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(216, 27, 96, 0.34);
        }

        .profile-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 1.05rem 1.15rem;
            border: 1px solid var(--border);
            border-radius: var(--radius-inner);
            margin-bottom: 0.85rem;
            background: var(--surface-inner);
            flex-wrap: wrap;
            transition: border-color 0.2s ease;
        }

        .profile-item:hover {
            border-color: var(--border-hover);
        }

        .profile-item-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-main);
        }

        .profile-item-info span {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 0.2rem;
        }

        .profile-item-price {
            color: var(--cyan) !important;
            font-weight: 700;
        }

        [data-theme="light"] .profile-item-price {
            color: var(--purple) !important;
        }

        .profile-item-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .cart-summary {
            margin-top: 1.25rem;
            padding-top: 1.15rem;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn-confirm {
            background: var(--grad-success);
            color: #FFFFFF;
            width: auto;
            box-shadow: 0 10px 26px rgba(16, 185, 129, 0.34);
        }

        .btn-confirm:hover {
            transform: translateY(-2px);
            box-shadow: 0 14px 30px rgba(6, 182, 212, 0.42);
        }
    </style>
</head>
<body>

    <!-- Piya Arka Plan Atmosferi -->
    <div class="ambient-bg" aria-hidden="true">
        <div class="ambient-orb orb-purple"></div>
        <div class="ambient-orb orb-fuchsia"></div>
        <div class="ambient-orb orb-cyan"></div>
    </div>

    <!-- Üst Bar -->
    <header>
        <div class="logo">
            <span class="piya-logo-icon" aria-hidden="true">
                <svg width="26" height="26" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="piyaNeonGrad" x1="4" y1="6" x2="28" y2="26" gradientUnits="userSpaceOnUse">
                            <stop offset="0%" stop-color="#38BDF8"/>
                            <stop offset="50%" stop-color="#A855F7"/>
                            <stop offset="100%" stop-color="#FF2E93"/>
                        </linearGradient>
                        <filter id="piyaGlow" x="-30%" y="-30%" width="160%" height="160%">
                            <feGaussianBlur stdDeviation="2.2" result="blur"/>
                            <feMerge>
                                <feMergeNode in="blur"/>
                                <feMergeNode in="SourceGraphic"/>
                            </feMerge>
                        </filter>
                    </defs>
                    <!-- Dış Neon Tüp -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="url(#piyaNeonGrad)" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" filter="url(#piyaGlow)"/>
                    <!-- İnce Beyaz Işık Çekirdeği -->
                    <path d="M5 9.5C5 8.1 6.1 7 7.5 7H12.5C14.4 7 16 8.6 16 10.5V24.5C16 23.1 14.9 22 13.5 22H7.5C6.1 22 5 20.9 5 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M27 9.5C27 8.1 25.9 7 24.5 7H19.5C17.6 7 16 8.6 16 10.5V24.5C16 23.1 17.1 22 18.5 22H24.5C25.9 22 27 20.9 27 19.5V9.5Z"
                          stroke="#FFFFFF" stroke-opacity="0.72" stroke-width="0.75" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </span>
            <span class="logo-text">KitapBul</span>
        </div>

        <div class="header-right">
            <div id="userBar" class="user-bar hidden">
                <span id="welcomeText" class="welcome-name"></span>
                <span id="roleBadge" class="role-badge"></span>
                <button id="toggleViewBtn" class="btn btn-outline hidden" onclick="toggleOwnerSearchView()">🔍 Tüm Dükkanlarda Ara</button>
                <button id="profileNavBtn" class="btn btn-outline" onclick="toggleProfileView()">
                    👤 Profilim <span id="navCartBadge" class="cart-count-pill hidden">0</span>
                </button>
                <button class="btn btn-outline" onclick="logout()">Çıkış Yap</button>
            </div>
            <button id="themeToggleBtn" class="theme-toggle" onclick="toggleTheme()" title="Tema Değiştir">
                ☀️ Açık Mod
            </button>
        </div>
    </header>

    <main>
        <!-- 1. GİRİŞ VE KAYIT EKRANI -->
        <section id="authSection" class="auth-wrapper">
            <div class="auth-banner">
                <h1>Yerel Kitabevi Rehberi</h1>
                <p>Hangi kitap hangi dükkanda, kaç adet ve ne kadara anında öğrenin.</p>
            </div>

            <div class="auth-tabs">
                <button id="tabLogin" class="auth-tab active" onclick="switchAuthTab('login')">Giriş Yap</button>
                <button id="tabRegister" class="auth-tab" onclick="switchAuthTab('register')">Üye Ol</button>
            </div>

            <div class="auth-body">
                <div id="authAlert" class="alert hidden"></div>

                <!-- GİRİŞ FORMU -->
                <form id="loginForm" onsubmit="handleLogin(event)">
                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>
                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="••••••" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Giriş Yap</button>
                </form>

                <!-- KAYIT FORMU -->
                <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                    <label style="display:block; font-size:0.85rem; font-weight:600; color:var(--text-secondary); margin-bottom:0.5rem;">Hesap Türü Seçin</label>
                    <div class="role-selector">
                        <label id="roleUserLabel" class="role-option selected" onclick="selectRole('user')">
                            <input type="radio" name="role" value="user" checked>
                            <strong>👤 Kullanıcı</strong>
                            <small>Kitap ve stok arar</small>
                        </label>
                        <label id="roleOwnerLabel" class="role-option" onclick="selectRole('owner')">
                            <input type="radio" name="role" value="owner">
                            <strong>🏪 Dükkan Sahibi</strong>
                            <small>Kitap ve fiyat yükler</small>
                        </label>
                    </div>

                    <div class="form-group">
                        <label>Ad Soyad</label>
                        <input type="text" id="regName" class="form-control" placeholder="Adınız Soyadınız" required>
                    </div>

                    <div class="form-group">
                        <label>E-posta Adresi</label>
                        <input type="email" id="regEmail" class="form-control" placeholder="ornek@mail.com" required>
                    </div>

                    <div class="form-group">
                        <label>Şifre</label>
                        <input type="password" id="regPassword" class="form-control" placeholder="En az 4 karakter" required minlength="4">
                    </div>

                    <!-- Dükkan Sahibi Ek Alanları -->
                    <div id="shopExtraFields" class="hidden">
                        <div class="form-group">
                            <label>Dükkan / Kitabevi Adı</label>
                            <input type="text" id="regShopName" class="form-control" placeholder="Örn: Çınar Kitabevi">
                        </div>
                        <div class="form-group">
                            <label>Dükkan Adresi ve İletişim</label>
                            <input type="text" id="regShopAddress" class="form-control" placeholder="Örn: Atatürk Cad. No:12 Merkez (0386 212 ..)">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Kaydı Tamamla</button>
                </form>
            </div>
        </section>

        <!-- 2. DÜKKAN SAHİBİ PANELİ -->
        <section id="ownerSection" class="hidden">
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Dükkan Adı</span>
                    <h3 id="statShopName">-</h3>
                </div>
                <div class="stat-card">
                    <span>Kayıtlı Kitap Çeşidi</span>
                    <h3 id="statBookTypes">0</h3>
                </div>
                <div class="stat-card">
                    <span>Toplam Stok Adedi</span>
                    <h3 id="statTotalStock">0</h3>
                </div>
            </div>

            <!-- Dükkan Fotoğrafları Paylaşım Paneli -->
            <div class="panel-card shop-photos-panel">
                <div class="shop-photos-header">
                    <h2>📸 Dükkan Fotoğrafları</h2>
                    <span id="shopPhotoCounter" class="photo-limit-badge">0 / 5 Fotoğraf</span>
                </div>

                <div id="photoAlert" class="alert hidden"></div>

                <input type="file" id="shopPhotoInput" accept="image/*" multiple class="hidden" onchange="handleShopPhotoUpload(event)">

                <div id="photoDropzone" class="photo-dropzone"
                     onclick="triggerShopPhotoInput()"
                     ondragover="handlePhotoDragOver(event)"
                     ondragleave="handlePhotoDragLeave(event)"
                     ondrop="handlePhotoDrop(event)">
                    <strong id="dropzoneTitle">📤 Dükkan fotoğrafı seçmek için tıklayın veya sürükleyip bırakın</strong>
                    <small>Tüm görsel formatları desteklenir (JPG, PNG, WebP, GIF, AVIF, BMP, SVG vb.) • En fazla 5 fotoğraf</small>
                </div>

                <div id="ownerPhotosGrid" class="owner-photos-grid"></div>
            </div>

            <div class="owner-layout">
                <!-- Sol: Yeni Kitap Ekleme Formu -->
                <div class="panel-card">
                    <h2>➕ Yeni Kitap / Stok Ekle</h2>
                    <div id="ownerAlert" class="alert hidden"></div>
                    <form id="addBookForm" onsubmit="handleAddBook(event)">
                        <div class="form-group">
                            <label>Kitap Adı</label>
                            <input type="text" id="bookTitle" class="form-control" placeholder="Örn: Olasılıksız" required>
                        </div>
                        <div class="form-group">
                            <label>Yazar</label>
                            <input type="text" id="bookAuthor" class="form-control" placeholder="Örn: Adam Fawer" required>
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="bookCategory" class="form-control">
                                <option value="Roman">Roman</option>
                                <option value="Bilim Kurgu">Bilim Kurgu</option>
                                <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                                <option value="Tarih">Tarih</option>
                                <option value="Akademik / Ders">Akademik / Ders</option>
                                <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                                <option value="Dergi">Dergi</option>
                                <option value="Bilişim">Bilişim</option>
                                <option value="Bilim">Bilim</option>
                                <option value="Coğrafya">Coğrafya</option>
                            </select>
                        </div>
                        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:0.75rem;">
                            <div class="form-group">
                                <label>Stok Adedi</label>
                                <input type="number" id="bookStock" class="form-control" min="0" value="5" required>
                            </div>
                            <div class="form-group">
                                <label>Satış Fiyatı (₺)</label>
                                <input type="number" id="bookPrice" class="form-control" min="1" step="0.5" placeholder="180" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Raf / Reyon Notu (İsteğe Bağlı)</label>
                            <input type="text" id="bookShelf" class="form-control" placeholder="Örn: A-3 Rafı">
                        </div>
                        <button type="submit" class="btn btn-primary">Kitabı Dükkana Ekle</button>
                    </form>
                </div>

                <!-- Sağ: Dükkandaki Kitaplar Tablosu -->
                <div class="panel-card">
                    <h2>📦 Dükkanımdaki Kitaplar ve Stok Yönetimi</h2>
                    <div class="table-responsive">
                        <table>
                            <thead>
                                <tr>
                                    <th>Kitap & Yazar</th>
                                    <th>Kategori / Raf</th>
                                    <th>Stok Durumu</th>
                                    <th>Fiyat (₺)</th>
                                    <th>İşlem</th>
                                </tr>
                            </thead>
                            <tbody id="ownerBooksTable"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. KULLANICI KİTAP ARAMA VE LİSTELEME EKRANI -->
        <section id="userSection" class="hidden">
            <div class="search-bar">
                <input type="text" id="searchInput" class="form-control" placeholder="🔍 Kitap adı, yazar veya dükkan adı ara..." oninput="renderUserBooks()">
                
                <select id="categoryFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Kategoriler</option>
                    <option value="Roman">Roman</option>
                    <option value="Bilim Kurgu">Bilim Kurgu</option>
                    <option value="Kişisel Gelişim">Kişisel Gelişim</option>
                    <option value="Tarih">Tarih</option>
                    <option value="Akademik / Ders">Akademik / Ders</option>
                    <option value="Çocuk & Gençlik">Çocuk & Gençlik</option>
                    <option value="Dergi">Dergi</option>
                    <option value="Bilişim">Bilişim</option>
                    <option value="Bilim">Bilim</option>
                    <option value="Coğrafya">Coğrafya</option>
                </select>

                <select id="shopFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="all">Tüm Dükkanlar</option>
                </select>

                <div class="price-range-group">
                    <input type="number" id="minPriceFilter" class="form-control" min="0" step="1" placeholder="Min ₺" oninput="renderUserBooks()">
                    <span style="color:var(--text-muted); font-weight:700;">-</span>
                    <input type="number" id="maxPriceFilter" class="form-control" min="0" step="1" placeholder="Max ₺" oninput="renderUserBooks()">
                </div>

                <select id="sortFilter" class="form-control" onchange="renderUserBooks()">
                    <option value="default">Sıralama: Önerilen</option>
                    <optgroup label="Popülerlik & Etkileşim">
                        <option value="popular">En Popüler (Satış + Beğeni)</option>
                        <option value="bestSellers">En Çok Satanlar</option>
                        <option value="mostLiked">En Çok Beğenilenler</option>
                        <option value="mostInCart">En Çok Sepete Eklenenler</option>
                        <option value="mostPhotos">Fotoğraflı Dükkanlar Önce</option>
                    </optgroup>
                    <optgroup label="Fiyat & Stok">
                        <option value="priceAsc">Fiyat: En Ucuzdan</option>
                        <option value="priceDesc">Fiyat: En Pahalıdan</option>
                        <option value="stockDesc">Stok: En Çoktan</option>
                        <option value="stockAsc">Stok: Tükenmek Üzere</option>
                    </optgroup>
                    <optgroup label="Tarih & Alfabetik">
                        <option value="newest">En Yeni Eklenenler</option>
                        <option value="oldest">En Eski Eklenenler</option>
                        <option value="titleAsc">Kitap Adı: A → Z</option>
                        <option value="titleDesc">Kitap Adı: Z → A</option>
                        <option value="authorAsc">Yazar: A → Z</option>
                        <option value="authorDesc">Yazar: Z → A</option>
                        <option value="shopAsc">Dükkan: A → Z</option>
                        <option value="categoryAsc">Kategori: A → Z</option>
                    </optgroup>
                </select>

                <label class="stock-checkbox-label">
                    <input type="checkbox" id="onlyInStock" onchange="renderUserBooks()">
                    Sadece Stokta Olanlar
                </label>
            </div>

            <div id="booksGrid" class="books-grid"></div>
        </section>

        <!-- 4. PROFİL SAYFASI -->
        <section id="profileSection" class="hidden">
            <div class="profile-header-bar">
                <h2 class="profile-title">👤 Profilim</h2>
                <button class="btn btn-outline" onclick="toggleProfileView()">← Geri Dön</button>
            </div>

            <div class="owner-layout">
                <!-- Sol: Hesap & İsim Düzenleme -->
                <div class="panel-card">
                    <h2>⚙️ Hesap Bilgileri</h2>
                    <div id="profileAlert" class="alert hidden"></div>
                    <form onsubmit="handleProfileUpdate(event)">
                        <div class="form-group">
                            <label>Ad Soyad</label>
                            <input type="text" id="profileNameInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>E-posta Adresi</label>
                            <input type="email" id="profileEmailDisplay" class="form-control" disabled>
                        </div>
                        <button type="submit" class="btn btn-primary">İsmi Güncelle</button>
                    </form>
                </div>

                <!-- Sağ: Sepet ve Beğenilen Kitaplar -->
                <div class="panel-card">
                    <div class="profile-tabs">
                        <button id="tabCartBtn" class="profile-tab-btn active" onclick="switchProfileTab('cart')">
                            🛒 Sepetim (<span id="cartTabCount">0</span>)
                        </button>
                        <button id="tabFavBtn" class="profile-tab-btn" onclick="switchProfileTab('favorites')">
                            ❤️ Beğendiğim Kitaplar (<span id="favTabCount">0</span>)
                        </button>
                    </div>

                    <div id="cartAlert" class="alert hidden"></div>

                    <!-- Sepet Sekmesi -->
                    <div id="profileCartPanel"></div>

                    <!-- Beğenilen Kitaplar Sekmesi -->
                    <div id="profileFavoritesPanel" class="hidden"></div>
                </div>
            </div>
        </section>
    </main>

    <!-- Dükkan Fotoğrafları Galeri (Lightbox) Modalı -->
    <div id="galleryModal" class="gallery-modal hidden" onclick="handleGalleryBackdropClick(event)">
        <div class="gallery-dialog">
            <div class="gallery-top">
                <div>
                    <span id="galleryShopTitle" class="gallery-title">Dükkan Fotoğrafları</span>
                    <span id="galleryCounter" class="gallery-counter">1 / 1</span>
                </div>
                <button class="btn btn-outline" onclick="closeGalleryModal()">✕ Kapat</button>
            </div>
            <div class="gallery-stage">
                <button id="galleryPrevBtn" class="gallery-nav-btn gallery-nav-prev" onclick="stepGallery(-1)" aria-label="Önceki fotoğraf">‹</button>
                <img id="galleryMainImg" src="" alt="Dükkan fotoğrafı">
                <button id="galleryNextBtn" class="gallery-nav-btn gallery-nav-next" onclick="stepGallery(1)" aria-label="Sonraki fotoğraf">›</button>
            </div>
            <div id="galleryThumbs" class="gallery-thumbs"></div>
        </div>
    </div>

    <script>
        // Piya Tema Yönetimi (Varsayılan: Piya Gece Neon Modu)
        function applyTheme(theme) {
            const safeTheme = theme === 'light' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', safeTheme);
            localStorage.setItem('kb_theme', safeTheme);
            const btn = document.getElementById('themeToggleBtn');
            if (btn) {
                btn.textContent = safeTheme === 'dark' ? '☀️ Açık Mod' : '🌙 Gece Neon';
            }
        }

        function toggleTheme() {
            const current = document.documentElement.getAttribute('data-theme') || 'dark';
            applyTheme(current === 'dark' ? 'light' : 'dark');
        }

        // Sabitler ve Durum Değişkenleri
        const MAX_SHOP_PHOTOS = 5;
        const DEFAULT_USERS = [];
        const DEFAULT_BOOKS = [];

        let users = [];
        let books = [];
        let currentUser = null;
        let selectedRegisterRole = 'user';
        let ownerViewingSearch = false;
        let profileOpen = false;
        let activeProfileTab = 'cart';
        let lastShopListSignature = '';

        // Galeri Modal Durumu
        let galleryState = {
            photos: [],
            shopName: '',
            index: 0
        };

        // Uygulama Başlatma
        function initApp() {
            applyTheme(localStorage.getItem('kb_theme') || 'dark');

            const storedUsers = localStorage.getItem('kb_users');
            const storedBooks = localStorage.getItem('kb_books');
            const storedSession = localStorage.getItem('kb_session');

            users = storedUsers ? JSON.parse(storedUsers) : DEFAULT_USERS;
            books = storedBooks ? JSON.parse(storedBooks) : DEFAULT_BOOKS;

            users.forEach(ensureUserFields);
            books.forEach(ensureBookFields);

            saveData();

            if (storedSession) {
                const parsedSession = JSON.parse(storedSession);
                const matchedUser = users.find(u => u.id === parsedSession.id);
                currentUser = matchedUser || parsedSession;
                ensureUserFields(currentUser);
                routeUser();
            }
        }

        function ensureUserFields(user) {
            if (!Array.isArray(user.favorites)) user.favorites = [];
            if (!Array.isArray(user.cart)) user.cart = [];
            if (!Array.isArray(user.shopPhotos)) user.shopPhotos = [];
        }

        function ensureBookFields(book) {
            if (typeof book.soldCount !== 'number' || isNaN(book.soldCount)) {
                book.soldCount = 0;
            }
            if (typeof book.createdAt !== 'number' || isNaN(book.createdAt)) {
                const idMatch = String(book.id || '').match(/^b_(\d+)$/);
                book.createdAt = idMatch ? parseInt(idMatch[1], 10) : 0;
            }
        }

        function getBookLikeCount(bookId) {
            return users.reduce((count, u) => {
                return count + (Array.isArray(u.favorites) && u.favorites.includes(bookId) ? 1 : 0);
            }, 0);
        }

        function getBookCartCount(bookId) {
            return users.reduce((total, u) => {
                if (!Array.isArray(u.cart)) return total;
                const entry = u.cart.find(c => c.bookId === bookId);
                return total + (entry ? entry.qty : 0);
            }, 0);
        }

        function getBookPopularityScore(book) {
            return ((book.soldCount || 0) * 3) + (getBookLikeCount(book.id) * 2) + getBookCartCount(book.id);
        }

        function getShopPhotosByOwner(ownerId, fallbackShopName) {
            let owner = users.find(u => u.id === ownerId);
            if (!owner && fallbackShopName) {
                owner = users.find(u => u.role === 'owner' && u.shopName === fallbackShopName);
            }
            return owner && Array.isArray(owner.shopPhotos) ? owner.shopPhotos : [];
        }

        function saveSessionLight(user) {
            try {
                const { shopPhotos, ...sessionWithoutPhotos } = user;
                localStorage.setItem('kb_session', JSON.stringify(sessionWithoutPhotos));
            } catch (err) {
                localStorage.setItem('kb_session', JSON.stringify({ id: user.id }));
            }
        }

        function syncCurrentUser() {
            const idx = users.findIndex(u => u.id === currentUser.id);
            if (idx !== -1) {
                users[idx] = currentUser;
            }
            const ok = saveData();
            if (!ok) return false;
            saveSessionLight(currentUser);
            updateNavCartBadge();
            return true;
        }

        function saveData() {
            try {
                localStorage.setItem('kb_users', JSON.stringify(users));
                localStorage.setItem('kb_books', JSON.stringify(books));
                return true;
            } catch (err) {
                return false;
            }
        }

        // Giriş / Kayıt Sekme Geçişi
        function switchAuthTab(tab) {
            hideAlert('authAlert');
            const isLogin = tab === 'login';
            document.getElementById('tabLogin').classList.toggle('active', isLogin);
            document.getElementById('tabRegister').classList.toggle('active', !isLogin);
            document.getElementById('loginForm').classList.toggle('hidden', !isLogin);
            document.getElementById('registerForm').classList.toggle('hidden', isLogin);
        }

        // Kayıt Olurken Rol Seçimi
        function selectRole(role) {
            selectedRegisterRole = role;
            document.getElementById('roleUserLabel').classList.toggle('selected', role === 'user');
            document.getElementById('roleOwnerLabel').classList.toggle('selected', role === 'owner');

            const shopFields = document.getElementById('shopExtraFields');
            const shopNameInput = document.getElementById('regShopName');
            const shopAddrInput = document.getElementById('regShopAddress');

            if (role === 'owner') {
                shopFields.classList.remove('hidden');
                shopNameInput.required = true;
                shopAddrInput.required = true;
            } else {
                shopFields.classList.add('hidden');
                shopNameInput.required = false;
                shopAddrInput.required = false;
            }
        }

        // Kayıt İşlemi
        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim().toLowerCase();
            const password = document.getElementById('regPassword').value;
            const shopName = document.getElementById('regShopName').value.trim();
            const shopAddress = document.getElementById('regShopAddress').value.trim();

            if (users.some(u => u.email === email)) {
                showAlert('authAlert', 'Bu e-posta adresi zaten kayıtlı!', 'error');
                return;
            }

            const newUser = {
                id: 'u_' + Date.now(),
                name,
                email,
                password,
                role: selectedRegisterRole,
                shopName: selectedRegisterRole === 'owner' ? shopName : null,
                shopAddress: selectedRegisterRole === 'owner' ? shopAddress : null,
                favorites: [],
                cart: [],
                shopPhotos: []
            };

            users.push(newUser);
            saveData();

            currentUser = newUser;
            saveSessionLight(currentUser);
            routeUser();
        }

        // Giriş İşlemi
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value.trim().toLowerCase();
            const password = document.getElementById('loginPassword').value;

            const found = users.find(u => u.email === email && u.password === password);
            if (!found) {
                showAlert('authAlert', 'Hatalı e-posta veya şifre girdiniz.', 'error');
                return;
            }

            ensureUserFields(found);
            currentUser = found;
            saveSessionLight(currentUser);
            routeUser();
        }

        // Çıkış İşlemi
        function logout() {
            closeGalleryModal();
            currentUser = null;
            ownerViewingSearch = false;
            profileOpen = false;
            localStorage.removeItem('kb_session');
            document.getElementById('userBar').classList.add('hidden');
            document.getElementById('ownerSection').classList.add('hidden');
            document.getElementById('userSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
        }

        // Kullanıcı Rolüne Göre Ekran Yönlendirme
        function routeUser() {
            profileOpen = false;
            document.getElementById('authSection').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
            document.getElementById('userBar').classList.remove('hidden');

            document.getElementById('welcomeText').textContent = currentUser.name;
            updateNavCartBadge();

            const badge = document.getElementById('roleBadge');
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (currentUser.role === 'owner') {
                badge.textContent = '🏪 Dükkan Sahibi';
                badge.classList.add('owner');
                toggleBtn.classList.remove('hidden');
                ownerViewingSearch = false;
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('ownerSection').classList.remove('hidden');
                document.getElementById('userSection').classList.add('hidden');
                renderOwnerDashboard();
            } else {
                badge.textContent = '👤 Kitapsever';
                badge.classList.remove('owner');
                toggleBtn.classList.add('hidden');
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            }
        }

        // Dükkan Sahibinin Arama Ekranına Geçişi
        function toggleOwnerSearchView() {
            profileOpen = false;
            document.getElementById('profileSection').classList.add('hidden');
            ownerViewingSearch = !ownerViewingSearch;
            const toggleBtn = document.getElementById('toggleViewBtn');

            if (ownerViewingSearch) {
                toggleBtn.textContent = '🏪 Dükkan Paneline Dön';
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.remove('hidden');
                renderUserBooks();
            } else {
                toggleBtn.textContent = '🔍 Tüm Dükkanlarda Ara';
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('ownerSection').classList.remove('hidden');
                renderOwnerDashboard();
            }
        }

        // --- DÜKKAN FOTOĞRAFLARI YÜKLEME, SİLME VE GALERİ ---
        function triggerShopPhotoInput() {
            ensureUserFields(currentUser);
            if (currentUser.shopPhotos.length >= MAX_SHOP_PHOTOS) {
                showAlert('photoAlert', `En fazla ${MAX_SHOP_PHOTOS} adet fotoğraf yükleyebilirsiniz. Yeni eklemek için mevcut bir fotoğrafı silin.`, 'error');
                return;
            }
            document.getElementById('shopPhotoInput').click();
        }

        function handlePhotoDragOver(e) {
            e.preventDefault();
            if (currentUser && currentUser.shopPhotos.length < MAX_SHOP_PHOTOS) {
                document.getElementById('photoDropzone').classList.add('dragover');
            }
        }

        function handlePhotoDragLeave(e) {
            e.preventDefault();
            document.getElementById('photoDropzone').classList.remove('dragover');
        }

        function handlePhotoDrop(e) {
            e.preventDefault();
            document.getElementById('photoDropzone').classList.remove('dragover');
            if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                processSelectedShopPhotos(Array.from(e.dataTransfer.files));
            }
        }

        function handleShopPhotoUpload(e) {
            const files = Array.from(e.target.files || []);
            e.target.value = '';
            if (files.length > 0) {
                processSelectedShopPhotos(files);
            }
        }

        function isSupportedImageFile(file) {
            if (file.type && file.type.startsWith('image/')) return true;
            return /\.(jpe?g|png|gif|webp|avif|bmp|svg|ico|tiff?|heic|heif|jfif|apng)$/i.test(file.name || '');
        }

        function readFileAsDataUrl(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result);
                reader.onerror = () => reject(new Error('Dosya okunamadı.'));
                reader.readAsDataURL(file);
            });
        }

        async function optimizeImageFile(file) {
            const rawDataUrl = await readFileAsDataUrl(file);
            const mime = (file.type || '').toLowerCase();

            // SVG veya animasyonlu GIF dosyalarını bozmadan koru
            if (mime === 'image/svg+xml' || mime === 'image/gif') {
                return rawDataUrl;
            }

            // Raster görselleri tarayıcı hafızasına uygun boyuta optimize et
            return new Promise(resolve => {
                const img = new Image();
                img.onload = () => {
                    try {
                        const maxDim = 960;
                        let { width, height } = img;
                        if (width > maxDim || height > maxDim) {
                            const ratio = Math.min(maxDim / width, maxDim / height);
                            width = Math.round(width * ratio);
                            height = Math.round(height * ratio);
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, width, height);

                        const webp = canvas.toDataURL('image/webp', 0.78);
                        if (webp.startsWith('data:image/webp')) {
                            resolve(webp.length < rawDataUrl.length ? webp : rawDataUrl);
                        } else {
                            const jpeg = canvas.toDataURL('image/jpeg', 0.8);
                            resolve(jpeg.length < rawDataUrl.length ? jpeg : rawDataUrl);
                        }
                    } catch (err) {
                        resolve(rawDataUrl);
                    }
                };
                img.onerror = () => resolve(rawDataUrl);
                img.src = rawDataUrl;
            });
        }

        async function processSelectedShopPhotos(files) {
            ensureUserFields(currentUser);
            const remaining = MAX_SHOP_PHOTOS - currentUser.shopPhotos.length;

            if (remaining <= 0) {
                showAlert('photoAlert', `En fazla ${MAX_SHOP_PHOTOS} adet fotoğraf yükleyebilirsiniz.`, 'error');
                return;
            }

            const imageFiles = files.filter(isSupportedImageFile);
            if (imageFiles.length === 0) {
                showAlert('photoAlert', 'Lütfen geçerli bir görsel dosyası seçin.', 'error');
                return;
            }

            const filesToProcess = imageFiles.slice(0, remaining);
            const skippedByLimit = imageFiles.length > remaining;
            const backupPhotos = [...currentUser.shopPhotos];
            let addedCount = 0;

            for (const file of filesToProcess) {
                try {
                    const dataUrl = await optimizeImageFile(file);
                    currentUser.shopPhotos.push({
                        id: 'ph_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
                        name: file.name || 'Dükkan Fotoğrafı',
                        dataUrl
                    });
                    addedCount++;
                } catch (err) {
                    // Okunamayan dosyayı atla
                }
            }

            if (addedCount === 0) {
                showAlert('photoAlert', 'Fotoğraf yüklenirken bir sorun oluştu.', 'error');
                return;
            }

            const saved = syncCurrentUser();
            if (!saved) {
                currentUser.shopPhotos = backupPhotos;
                syncCurrentUser();
                showAlert('photoAlert', 'Tarayıcı depolama alanı doldu. Daha küçük boyutlu görseller seçip tekrar deneyin.', 'error');
                renderOwnerShopPhotos();
                return;
            }

            renderOwnerShopPhotos();
            if (skippedByLimit) {
                showAlert('photoAlert', `${addedCount} fotoğraf eklendi. En fazla ${MAX_SHOP_PHOTOS} fotoğraf sınırına ulaşıldı.`, 'success');
            } else {
                showAlert('photoAlert', `${addedCount} dükkan fotoğrafı başarıyla paylaşıldı!`, 'success');
            }
        }

        function deleteShopPhoto(photoId) {
            ensureUserFields(currentUser);
            currentUser.shopPhotos = currentUser.shopPhotos.filter(p => p.id !== photoId);
            syncCurrentUser();
            renderOwnerShopPhotos();
            showAlert('photoAlert', 'Fotoğraf kaldırıldı.', 'success');
        }

        function renderOwnerShopPhotos() {
            ensureUserFields(currentUser);
            const photos = currentUser.shopPhotos;
            const count = photos.length;
            const isFull = count >= MAX_SHOP_PHOTOS;

            const counterEl = document.getElementById('shopPhotoCounter');
            counterEl.textContent = `${count} / ${MAX_SHOP_PHOTOS} Fotoğraf`;
            counterEl.classList.toggle('full', isFull);

            const dropzone = document.getElementById('photoDropzone');
            dropzone.classList.toggle('disabled', isFull);
            document.getElementById('dropzoneTitle').textContent = isFull
                ? '✅ 5 fotoğraf sınırına ulaşıldı (Yeni eklemek için mevcut bir fotoğrafı silin)'
                : '📤 Dükkan fotoğrafı seçmek için tıklayın veya sürükleyip bırakın';

            const grid = document.getElementById('ownerPhotosGrid');
            if (count === 0) {
                grid.innerHTML = `<div style="grid-column:1 / -1; text-align:center; padding:0.75rem; font-size:0.85rem; color:var(--text-muted);">Henüz dükkan fotoğrafı eklemediniz. Eklediğiniz fotoğraflar kitap kartlarınızda kullanıcılara görünür.</div>`;
                return;
            }

            grid.innerHTML = photos.map((photo, idx) => `
                <div class="owner-photo-card">
                    <img src="${photo.dataUrl}" alt="${escapeHtml(photo.name)}" onclick="openShopGallery('${currentUser.id}', ${idx})">
                    <button class="photo-remove-btn" title="Fotoğrafı Sil" onclick="deleteShopPhoto('${photo.id}')">×</button>
                </div>
            `).join('');
        }

        function openShopGallery(ownerId, startIndex) {
            const owner = users.find(u => u.id === ownerId);
            const photos = owner && Array.isArray(owner.shopPhotos) ? owner.shopPhotos : [];
            if (photos.length === 0) return;

            galleryState = {
                photos,
                shopName: owner.shopName || 'Dükkan Fotoğrafları',
                index: Math.max(0, Math.min(startIndex || 0, photos.length - 1))
            };

            document.getElementById('galleryModal').classList.remove('hidden');
            renderGalleryModal();
        }

        function renderGalleryModal() {
            const { photos, shopName, index } = galleryState;
            if (!photos.length) return;

            document.getElementById('galleryShopTitle').textContent = `🏪 ${shopName}`;
            document.getElementById('galleryCounter').textContent = `${index + 1} / ${photos.length}`;

            const mainImg = document.getElementById('galleryMainImg');
            mainImg.src = photos[index].dataUrl;
            mainImg.alt = `${shopName} - Fotoğraf ${index + 1}`;

            const showNav = photos.length > 1;
            document.getElementById('galleryPrevBtn').classList.toggle('hidden', !showNav);
            document.getElementById('galleryNextBtn').classList.toggle('hidden', !showNav);

            document.getElementById('galleryThumbs').innerHTML = photos.map((photo, i) => `
                <button class="gallery-thumb-item ${i === index ? 'active' : ''}" onclick="setGalleryIndex(${i})">
                    <img src="${photo.dataUrl}" alt="Önizleme ${i + 1}">
                </button>
            `).join('');
        }

        function stepGallery(delta) {
            const total = galleryState.photos.length;
            if (total <= 1) return;
            galleryState.index = (galleryState.index + delta + total) % total;
            renderGalleryModal();
        }

        function setGalleryIndex(idx) {
            galleryState.index = idx;
            renderGalleryModal();
        }

        function closeGalleryModal() {
            const modal = document.getElementById('galleryModal');
            if (modal) modal.classList.add('hidden');
        }

        function handleGalleryBackdropClick(e) {
            if (e.target.id === 'galleryModal') {
                closeGalleryModal();
            }
        }

        document.addEventListener('keydown', (e) => {
            const modal = document.getElementById('galleryModal');
            if (!modal || modal.classList.contains('hidden')) return;
            if (e.key === 'Escape') closeGalleryModal();
            if (e.key === 'ArrowLeft') stepGallery(-1);
            if (e.key === 'ArrowRight') stepGallery(1);
        });

        // Dükkan Sahibi: Kitap Ekleme
        function handleAddBook(e) {
            e.preventDefault();
            const title = document.getElementById('bookTitle').value.trim();
            const author = document.getElementById('bookAuthor').value.trim();
            const category = document.getElementById('bookCategory').value;
            const stock = parseInt(document.getElementById('bookStock').value, 10);
            const price = parseFloat(document.getElementById('bookPrice').value);
            const shelf = document.getElementById('bookShelf').value.trim() || 'Belirtilmedi';
            const now = Date.now();

            const newBook = {
                id: 'b_' + now,
                ownerId: currentUser.id,
                shopName: currentUser.shopName,
                shopAddress: currentUser.shopAddress,
                title,
                author,
                category,
                stock,
                price,
                shelf,
                soldCount: 0,
                createdAt: now
            };

            books.unshift(newBook);
            saveData();
            e.target.reset();
            document.getElementById('bookStock').value = 5;

            showAlert('ownerAlert', `"${title}" başarıyla dükkan envanterine eklendi!`, 'success');
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Stok Güncelleme
        function changeStock(bookId, delta) {
            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (!book) return;

            book.stock = Math.max(0, book.stock + delta);
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi: Fiyat Güncelleme
        function updatePrice(bookId, newPrice) {
            const parsed = parseFloat(newPrice);
            if (isNaN(parsed) || parsed <= 0) return;

            const book = books.find(b => b.id === bookId && b.ownerId === currentUser.id);
            if (book) {
                book.price = parsed;
                saveData();
            }
        }

        // Dükkan Sahibi: Kitap Silme
        function deleteBook(bookId) {
            books = books.filter(b => !(b.id === bookId && b.ownerId === currentUser.id));
            saveData();
            renderOwnerDashboard();
        }

        // Dükkan Sahibi Panelini Çiz
        function renderOwnerDashboard() {
            const myBooks = books.filter(b => b.ownerId === currentUser.id);
            const totalStock = myBooks.reduce((sum, b) => sum + b.stock, 0);

            document.getElementById('statShopName').textContent = currentUser.shopName;
            document.getElementById('statBookTypes').textContent = myBooks.length;
            document.getElementById('statTotalStock').textContent = totalStock;

            renderOwnerShopPhotos();

            const tbody = document.getElementById('ownerBooksTable');
            if (myBooks.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:2rem; color:var(--text-muted);">Henüz dükkanınıza kitap eklemediniz. Sol taraftaki formdan ekleyebilirsiniz.</td></tr>`;
                return;
            }

            tbody.innerHTML = myBooks.map(book => `
                <tr>
                    <td>
                        <strong class="table-book-title">${escapeHtml(book.title)}</strong>
                        <span class="table-book-author">${escapeHtml(book.author)}</span>
                    </td>
                    <td>
                        <span class="category-tag">${escapeHtml(book.category)}</span>
                        <div class="table-shelf">📍 ${escapeHtml(book.shelf)}</div>
                    </td>
                    <td>
                        <div class="stock-control">
                            <button class="stock-btn" onclick="changeStock('${book.id}', -1)">-</button>
                            <span class="stock-val ${book.stock > 0 ? 'in' : 'out'}">${book.stock}</span>
                            <button class="stock-btn" onclick="changeStock('${book.id}', 1)">+</button>
                        </div>
                    </td>
                    <td>
                        <input type="number" class="form-control" style="width:98px; padding:0.4rem 0.6rem;" value="${book.price}" min="1" step="0.5" onchange="updatePrice('${book.id}', this.value)">
                    </td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteBook('${book.id}')">Sil</button>
                    </td>
                </tr>
            `).join('');
        }

        // Dükkan Seçimi Filtresini Güncelle
        function populateShopFilter() {
            const shopSelect = document.getElementById('shopFilter');
            if (!shopSelect) return;

            const shopSet = new Set();
            users.forEach(u => {
                if (u.role === 'owner' && u.shopName) shopSet.add(u.shopName);
            });
            books.forEach(b => {
                if (b.shopName) shopSet.add(b.shopName);
            });

            const sortedShops = Array.from(shopSet).sort((a, b) => a.localeCompare(b, 'tr'));
            const signature = sortedShops.join('|');
            if (signature === lastShopListSignature) return;

            lastShopListSignature = signature;
            const currentVal = shopSelect.value;

            shopSelect.innerHTML = `<option value="all">Tüm Dükkanlar</option>` +
                sortedShops.map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`).join('');

            shopSelect.value = sortedShops.includes(currentVal) ? currentVal : 'all';
        }

        // Kullanıcı: Kitapları Filtrele ve Listele
        function renderUserBooks() {
            populateShopFilter();

            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const category = document.getElementById('categoryFilter').value;
            const selectedShop = document.getElementById('shopFilter').value;
            const minPriceVal = document.getElementById('minPriceFilter').value;
            const maxPriceVal = document.getElementById('maxPriceFilter').value;
            const minPrice = minPriceVal !== '' ? parseFloat(minPriceVal) : null;
            const maxPrice = maxPriceVal !== '' ? parseFloat(maxPriceVal) : null;
            const sort = document.getElementById('sortFilter').value;
            const onlyInStock = document.getElementById('onlyInStock').checked;

            let filtered = books.filter(b => {
                ensureBookFields(b);
                const matchesQuery =
                    b.title.toLowerCase().includes(query) ||
                    b.author.toLowerCase().includes(query) ||
                    b.shopName.toLowerCase().includes(query);
                const matchesCategory = category === 'all' || b.category === category;
                const matchesShop = selectedShop === 'all' || b.shopName === selectedShop;
                const matchesMinPrice = minPrice === null || isNaN(minPrice) || b.price >= minPrice;
                const matchesMaxPrice = maxPrice === null || isNaN(maxPrice) || b.price <= maxPrice;
                const matchesStock = !onlyInStock || b.stock > 0;
                return matchesQuery && matchesCategory && matchesShop && matchesMinPrice && matchesMaxPrice && matchesStock;
            });

            if (sort === 'popular') {
                filtered.sort((a, b) =>
                    (getBookPopularityScore(b) - getBookPopularityScore(a)) ||
                    (b.createdAt - a.createdAt)
                );
            } else if (sort === 'bestSellers') {
                filtered.sort((a, b) => (b.soldCount - a.soldCount) || (getBookLikeCount(b.id) - getBookLikeCount(a.id)));
            } else if (sort === 'mostLiked') {
                filtered.sort((a, b) => (getBookLikeCount(b.id) - getBookLikeCount(a.id)) || (b.soldCount - a.soldCount));
            } else if (sort === 'mostInCart') {
                filtered.sort((a, b) => (getBookCartCount(b.id) - getBookCartCount(a.id)) || (b.soldCount - a.soldCount));
            } else if (sort === 'mostPhotos') {
                filtered.sort((a, b) => {
                    const photoDiff = getShopPhotosByOwner(b.ownerId, b.shopName).length - getShopPhotosByOwner(a.ownerId, a.shopName).length;
                    return photoDiff || (b.soldCount - a.soldCount);
                });
            } else if (sort === 'newest') {
                filtered.sort((a, b) => b.createdAt - a.createdAt);
            } else if (sort === 'oldest') {
                filtered.sort((a, b) => a.createdAt - b.createdAt);
            } else if (sort === 'priceAsc') {
                filtered.sort((a, b) => a.price - b.price);
            } else if (sort === 'priceDesc') {
                filtered.sort((a, b) => b.price - a.price);
            } else if (sort === 'stockDesc') {
                filtered.sort((a, b) => b.stock - a.stock);
            } else if (sort === 'stockAsc') {
                filtered.sort((a, b) => {
                    const aOut = a.stock <= 0 ? 1 : 0;
                    const bOut = b.stock <= 0 ? 1 : 0;
                    if (aOut !== bOut) return aOut - bOut;
                    return a.stock - b.stock;
                });
            } else if (sort === 'titleAsc') {
                filtered.sort((a, b) => a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'titleDesc') {
                filtered.sort((a, b) => b.title.localeCompare(a.title, 'tr'));
            } else if (sort === 'authorAsc') {
                filtered.sort((a, b) => a.author.localeCompare(b.author, 'tr') || a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'authorDesc') {
                filtered.sort((a, b) => b.author.localeCompare(a.author, 'tr') || a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'shopAsc') {
                filtered.sort((a, b) => a.shopName.localeCompare(b.shopName, 'tr') || a.title.localeCompare(b.title, 'tr'));
            } else if (sort === 'categoryAsc') {
                filtered.sort((a, b) => a.category.localeCompare(b.category, 'tr') || a.title.localeCompare(b.title, 'tr'));
            }

            const grid = document.getElementById('booksGrid');
            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="empty-state">
                        <h3>Aradığınız kriterlere uygun kitap bulunamadı.</h3>
                        <p style="margin-top:0.4rem;">Farklı bir kitap adı yazabilir veya filtreleri temizleyebilirsiniz.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(book => {
                const isFav = currentUser && currentUser.favorites.includes(book.id);
                const likeCount = getBookLikeCount(book.id);
                const totalCartCount = getBookCartCount(book.id);
                const soldCount = book.soldCount || 0;
                const cartEntry = currentUser && currentUser.cart.find(c => c.bookId === book.id);
                const inCartQty = cartEntry ? cartEntry.qty : 0;
                const shopPhotos = getShopPhotosByOwner(book.ownerId, book.shopName);

                const shopPhotosHtml = shopPhotos.length > 0 ? `
                    <div class="shop-photos-strip">
                        <div class="shop-photos-strip-label">
                            <span>📸 Dükkan Fotoğrafları (${shopPhotos.length})</span>
                            <span style="color:var(--cyan); font-size:0.72rem;">Büyütmek için tıkla</span>
                        </div>
                        <div class="shop-thumbs-row">
                            ${shopPhotos.slice(0, MAX_SHOP_PHOTOS).map((photo, idx) => `
                                <button type="button" class="shop-thumb-btn" onclick="openShopGallery('${book.ownerId}', ${idx})" title="Dükkan fotoğrafını büyüt">
                                    <img src="${photo.dataUrl}" alt="${escapeHtml(book.shopName)} fotoğraf ${idx + 1}">
                                </button>
                            `).join('')}
                        </div>
                    </div>
                ` : '';

                return `
                <div class="book-card">
                    <div>
                        <div class="book-header">
                            <span class="category-tag">${escapeHtml(book.category)}</span>
                            <span class="stock-badge ${book.stock > 0 ? 'stock-in' : 'stock-out'}">
                                ${book.stock > 0 ? `Stokta: ${book.stock} Adet` : 'Tükendi'}
                            </span>
                        </div>
                        <div class="book-title">${escapeHtml(book.title)}</div>
                        <div class="book-author">✍️ ${escapeHtml(book.author)}</div>
                        <div class="book-metrics">
                            <span>🔥 ${soldCount} Satış</span>
                            <span>❤️ ${likeCount} Beğeni</span>
                            <span>🛒 ${totalCartCount} Sepette</span>
                        </div>

                        <div class="shop-info">
                            <strong>🏪 ${escapeHtml(book.shopName)}</strong>
                            <p>📍 ${escapeHtml(book.shopAddress)}</p>
                            <p>🗂️ Raf/Reyon: ${escapeHtml(book.shelf || 'Belirtilmedi')}</p>
                            ${shopPhotosHtml}
                        </div>
                    </div>

                    <div>
                        <div class="book-footer">
                            <span class="price-label">Dükkan Satış Fiyatı</span>
                            <span class="price-tag">${book.price.toFixed(2)} ₺</span>
                        </div>
                        <div class="book-actions">
                            <button class="btn-fav ${isFav ? 'active' : ''}" onclick="toggleFavorite('${book.id}')">
                                ${isFav ? '❤️ Beğenildi' : '🤍 Beğen'}
                            </button>
                            <button class="btn-cart" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? (inCartQty > 0 ? `🛒 Sepette (${inCartQty})` : '🛒 Sepete Ekle') : 'Stokta Yok'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        }

        // --- PROFİL, BEĞENİ VE SEPET FONKSİYONLARI ---
        function toggleProfileView() {
            profileOpen = !profileOpen;

            if (profileOpen) {
                document.getElementById('ownerSection').classList.add('hidden');
                document.getElementById('userSection').classList.add('hidden');
                document.getElementById('profileSection').classList.remove('hidden');
                renderProfile();
            } else {
                document.getElementById('profileSection').classList.add('hidden');
                if (currentUser.role === 'owner' && !ownerViewingSearch) {
                    document.getElementById('ownerSection').classList.remove('hidden');
                    renderOwnerDashboard();
                } else {
                    document.getElementById('userSection').classList.remove('hidden');
                    renderUserBooks();
                }
            }
        }

        function switchProfileTab(tab) {
            activeProfileTab = tab;
            const isCart = tab === 'cart';
            document.getElementById('tabCartBtn').classList.toggle('active', isCart);
            document.getElementById('tabFavBtn').classList.toggle('active', !isCart);
            document.getElementById('profileCartPanel').classList.toggle('hidden', !isCart);
            document.getElementById('profileFavoritesPanel').classList.toggle('hidden', isCart);
        }

        function handleProfileUpdate(e) {
            e.preventDefault();
            const newName = document.getElementById('profileNameInput').value.trim();
            if (!newName) return;

            currentUser.name = newName;
            document.getElementById('welcomeText').textContent = newName;
            syncCurrentUser();
            showAlert('profileAlert', 'İsminiz başarıyla güncellendi!', 'success');
        }

        function toggleFavorite(bookId) {
            ensureUserFields(currentUser);
            const idx = currentUser.favorites.indexOf(bookId);
            if (idx === -1) {
                currentUser.favorites.push(bookId);
            } else {
                currentUser.favorites.splice(idx, 1);
            }
            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function addToCart(bookId) {
            ensureUserFields(currentUser);
            const book = books.find(b => b.id === bookId);
            if (!book || book.stock <= 0) return;

            const existing = currentUser.cart.find(c => c.bookId === bookId);
            if (existing) {
                if (existing.qty < book.stock) {
                    existing.qty += 1;
                }
            } else {
                currentUser.cart.push({ bookId, qty: 1 });
            }

            syncCurrentUser();
            if (profileOpen) {
                renderProfile();
            } else {
                renderUserBooks();
            }
        }

        function changeCartQty(bookId, delta) {
            const book = books.find(b => b.id === bookId);
            const item = currentUser.cart.find(c => c.bookId === bookId);
            if (!item) return;

            const nextQty = item.qty + delta;
            if (nextQty <= 0) {
                removeFromCart(bookId);
                return;
            }
            if (book && nextQty > book.stock) return;

            item.qty = nextQty;
            syncCurrentUser();
            renderProfile();
        }

        function removeFromCart(bookId) {
            currentUser.cart = currentUser.cart.filter(c => c.bookId !== bookId);
            syncCurrentUser();
            renderProfile();
        }

        function clearCart() {
            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
        }

        function checkoutCart() {
            const validItems = currentUser.cart
                .map(c => ({ item: c, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book && entry.book.stock >= entry.item.qty);

            if (validItems.length === 0) {
                showAlert('cartAlert', 'Sepetinizde onaylanabilecek uygun stoklu kitap bulunmuyor.', 'error');
                return;
            }

            validItems.forEach(({ item, book }) => {
                ensureBookFields(book);
                book.stock = Math.max(0, book.stock - item.qty);
                book.soldCount += item.qty;
            });

            currentUser.cart = [];
            syncCurrentUser();
            renderProfile();
            showAlert('cartAlert', 'Siparişiniz onaylandı ve dükkan stokları güncellendi!', 'success');
        }

        function updateNavCartBadge() {
            const badge = document.getElementById('navCartBadge');
            if (!currentUser || !Array.isArray(currentUser.cart)) {
                badge.classList.add('hidden');
                return;
            }
            const totalItems = currentUser.cart
                .filter(c => books.some(b => b.id === c.bookId))
                .reduce((sum, c) => sum + c.qty, 0);

            if (totalItems > 0) {
                badge.textContent = totalItems;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderProfile() {
            ensureUserFields(currentUser);
            document.getElementById('profileNameInput').value = currentUser.name;
            document.getElementById('profileEmailDisplay').value = currentUser.email;

            const cartItems = currentUser.cart
                .map(c => ({ qty: c.qty, book: books.find(b => b.id === c.bookId) }))
                .filter(entry => entry.book);

            const favBooks = currentUser.favorites
                .map(id => books.find(b => b.id === id))
                .filter(Boolean);

            const totalCartCount = cartItems.reduce((sum, entry) => sum + entry.qty, 0);
            document.getElementById('cartTabCount').textContent = totalCartCount;
            document.getElementById('favTabCount').textContent = favBooks.length;

            // Sepet Paneli
            const cartPanel = document.getElementById('profileCartPanel');
            if (cartItems.length === 0) {
                cartPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Sepetiniz şu an boş.</h3>
                        <p style="margin-top:0.4rem;">Kitap listeleme ekranından beğendiğiniz kitapları sepetinize ekleyebilirsiniz.</p>
                    </div>
                `;
            } else {
                const grandTotal = cartItems.reduce((sum, e) => sum + e.book.price * e.qty, 0);
                cartPanel.innerHTML = `
                    ${cartItems.map(({ book, qty }) => `
                        <div class="profile-item">
                            <div class="profile-item-info">
                                <strong>${escapeHtml(book.title)}</strong>
                                <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                                <span class="profile-item-price">Birim: ${book.price.toFixed(2)} ₺ | Ara Toplam: ${(book.price * qty).toFixed(2)} ₺</span>
                            </div>
                            <div class="profile-item-controls">
                                <div class="stock-control">
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', -1)">-</button>
                                    <span style="min-width:24px; text-align:center; font-weight:700;">${qty}</span>
                                    <button class="stock-btn" onclick="changeCartQty('${book.id}', 1)">+</button>
                                </div>
                                <button class="btn btn-danger" onclick="removeFromCart('${book.id}')">Kaldır</button>
                            </div>
                        </div>
                    `).join('')}

                    <div class="cart-summary">
                        <div>
                            <span style="font-size:0.85rem; color:var(--text-muted); display:block;">Toplam Tutar</span>
                            <span class="price-tag">${grandTotal.toFixed(2)} ₺</span>
                        </div>
                        <div style="display:flex; gap:0.55rem; flex-wrap:wrap;">
                            <button class="btn btn-outline" onclick="clearCart()">Sepeti Temizle</button>
                            <button class="btn btn-confirm" onclick="checkoutCart()">Siparişi Onayla</button>
                        </div>
                    </div>
                `;
            }

            // Beğenilen Kitaplar Paneli
            const favPanel = document.getElementById('profileFavoritesPanel');
            if (favBooks.length === 0) {
                favPanel.innerHTML = `
                    <div class="empty-state" style="padding:2rem;">
                        <h3>Henüz beğendiğiniz bir kitap yok.</h3>
                        <p style="margin-top:0.4rem;">Kitap kartlarındaki 🤍 Beğen butonuna tıklayarak listenizi oluşturabilirsiniz.</p>
                    </div>
                `;
            } else {
                favPanel.innerHTML = favBooks.map(book => `
                    <div class="profile-item">
                        <div class="profile-item-info">
                            <strong>${escapeHtml(book.title)}</strong>
                            <span>✍️ ${escapeHtml(book.author)} • 🏪 ${escapeHtml(book.shopName)}</span>
                            <span class="profile-item-price">${book.price.toFixed(2)} ₺ • ${book.stock > 0 ? `Stokta: ${book.stock}` : 'Tükendi'}</span>
                        </div>
                        <div class="profile-item-controls">
                            <button class="btn-cart" style="flex:none;" onclick="addToCart('${book.id}')" ${book.stock <= 0 ? 'disabled' : ''}>
                                ${book.stock > 0 ? '🛒 Sepete Ekle' : 'Stokta Yok'}
                            </button>
                            <button class="btn btn-danger" onclick="toggleFavorite('${book.id}')">Beğeniden Çıkar</button>
                        </div>
                    </div>
                `).join('');
            }

            switchProfileTab(activeProfileTab);
        }

        // Yardımcı Fonksiyonlar
        function showAlert(id, message, type) {
            const el = document.getElementById(id);
            el.textContent = message;
            el.className = `alert ${type === 'error' ? 'alert-error' : 'alert-success'}`;
            el.classList.remove('hidden');
            setTimeout(() => el.classList.add('hidden'), 3500);
        }

        function hideAlert(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        initApp();
    </script>
</body>
</html>



BEN NE YAPTIM:HEPSİNİ
