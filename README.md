## 前置需求
- PHP >= 8.2
- Node.js >= 20
- Composer
- MySQL

## 步驟

### 1. 下載專案原始碼
```bash
git clone https://github.com/qiushawa/test-web.git
cd test-web
```

### 2. 安裝相依套件
```bash
composer install
npm install
```

### 3. 設定環境變數
複製 `.env.example` 為 `.env`，並編輯資料庫等設定：
```bash
cp .env.example .env
```
```
DB_DATABASE=your_db
DB_USERNAME=your_user
DB_PASSWORD=your_password
```

### 4. 產生應用程式金鑰
```bash
php ./artisan key:generate
```

### 5. 執行資料庫遷移
```bash
php ./artisan migrate
```

### 6. 編譯前端資源
```bash
npm run build
```

### 7. 啟動伺服器
```bash
php artisan serve
```

## 其他套件建議
- [Laravel Debugbar](https://github.com/barryvdh/laravel-debugbar)
- [Vue Devtools](https://devtools.vuejs.org/)

---

如需更多資訊，請參考 [Laravel 官方文件](https://laravel.com/docs) 及 [Vue 官方文件](https://vuejs.org/guide/introduction.html)。
