Below is the complete, production-ready **AXON** short URL web application built entirely with PHP, MySQL, TailwindCSS, Phosphor Icons, DM Sans, and Mona Sans Wide, with zero code comments in any file.

### Project Structure

```text
axon/
├── .htaccess
├── api.php
├── analytics.php
├── config/
│   └── database.php
├── dashboard.php
├── database.sql
├── includes/
│   ├── footer.php
│   ├── functions.php
│   └── header.php
├── index.php
├── login.php
├── logout.php
├── profile.php
├── redirect.php
├── register.php
└── router.php
```

---

### 1. `database.sql`

```sql
CREATE DATABASE IF NOT EXISTS axon_shortener CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE axon_shortener;

CREATE TABLE IF NOT EXISTS users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(191) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS short_urls (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id INT UNSIGNED NULL,
    short_code VARCHAR(32) NOT NULL UNIQUE,
    original_url TEXT NOT NULL,
    title VARCHAR(180) NULL,
    clicks INT UNSIGNED NOT NULL DEFAULT 0,
    is_active TINYINT(1) NOT NULL DEFAULT 1,
    expires_at DATETIME NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_short_code (short_code),
    INDEX idx_user_id (user_id),
    CONSTRAINT fk_short_urls_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS url_clicks (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    short_url_id INT UNSIGNED NOT NULL,
    ip_address VARCHAR(45) NULL,
    user_agent VARCHAR(512) NULL,
    referer VARCHAR(512) NULL,
    device_type VARCHAR(32) NOT NULL DEFAULT 'Desktop',
    browser VARCHAR(64) NOT NULL DEFAULT 'Other',
    clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_short_url_id (short_url_id),
    INDEX idx_clicked_at (clicked_at),
    CONSTRAINT fk_url_clicks_url FOREIGN KEY (short_url_id) REFERENCES short_urls(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 2. `.htaccess`

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([a-zA-Z0-9_-]{2,32})/?$ redirect.php?c=$1 [L,QSA]
```

---

### 3. `router.php`

```php
<?php
$uri = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$filePath = __DIR__ . $uri;

if ($uri !== '/' && file_exists($filePath) && !is_dir($filePath)) {
    return false;
}

$trimmed = trim($uri, '/');
if ($trimmed === '') {
    require __DIR__ . '/index.php';
    exit;
}

if (preg_match('/^([a-zA-Z0-9_-]{2,32})$/', $trimmed, $matches)) {
    $phpFile = __DIR__ . '/' . $matches[1] . '.php';
    if (file_exists($phpFile)) {
        require $phpFile;
        exit;
    }
    $_GET['c'] = $matches[1];
    require __DIR__ . '/redirect.php';
    exit;
}

http_response_code(404);
require __DIR__ . '/redirect.php';
```

---

### 4. `config/database.php`

```php
<?php
define('DB_HOST', '127.0.0.1');
define('DB_NAME', 'axon_shortener');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_CHARSET', 'utf8mb4');

$protocol = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';
$host = $_SERVER['HTTP_HOST'] ?? 'localhost';
$scriptDir = str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME'] ?? ''));
$basePath = rtrim($scriptDir, '/');
if ($basePath === '/' || $basePath === '\\') {
    $basePath = '';
}
define('BASE_URL', $protocol . '://' . $host . $basePath);
define('APP_NAME', 'AXON');

function get_db(): PDO
{
    static $pdo = null;
    if ($pdo === null) {
        $dsn = 'mysql:host=' . DB_HOST . ';dbname=' . DB_NAME . ';charset=' . DB_CHARSET;
        $options = [
            PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES => false,
        ];
        $pdo = new PDO($dsn, DB_USER, DB_PASS, $options);
    }
    return $pdo;
}
```

---

### 5. `includes/functions.php`

```php
<?php
if (session_status() === PHP_SESSION_NONE) {
    session_set_cookie_params([
        'lifetime' => 0,
        'path' => '/',
        'httponly' => true,
        'samesite' => 'Lax',
    ]);
    session_start();
}

function e(?string $value): string
{
    return htmlspecialchars((string)$value, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

function csrf_token(): string
{
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verify_csrf(?string $token): bool
{
    return is_string($token) && !empty($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}

function is_logged_in(): bool
{
    return !empty($_SESSION['user_id']);
}

function current_user(): ?array
{
    if (!is_logged_in()) {
        return null;
    }
    static $user = null;
    if ($user === null) {
        $stmt = get_db()->prepare('SELECT id, name, email, created_at FROM users WHERE id = ? LIMIT 1');
        $stmt->execute([$_SESSION['user_id']]);
        $user = $stmt->fetch() ?: null;
        if (!$user) {
            unset($_SESSION['user_id']);
        }
    }
    return $user;
}

function require_auth(): void
{
    if (!is_logged_in() || current_user() === null) {
        set_flash('error', 'Please sign in to access your workspace.');
        header('Location: ' . BASE_URL . '/login.php');
        exit;
    }
}

function set_flash(string $type, string $message): void
{
    $_SESSION['flash'] = ['type' => $type, 'message' => $message];
}

function get_flash(): ?array
{
    if (!empty($_SESSION['flash'])) {
        $flash = $_SESSION['flash'];
        unset($_SESSION['flash']);
        return $flash;
    }
    return null;
}

function is_valid_url(string $url): bool
{
    if (!filter_var($url, FILTER_VALIDATE_URL)) {
        return false;
    }
    $scheme = strtolower((string)parse_url($url, PHP_URL_SCHEME));
    return in_array($scheme, ['http', 'https'], true);
}

function is_reserved_slug(string $slug): bool
{
    $reserved = [
        'login', 'register', 'logout', 'dashboard', 'analytics',
        'profile', 'api', 'redirect', 'index', 'config', 'includes',
        'assets', 'admin', 'router', 'database'
    ];
    return in_array(strtolower($slug), $reserved, true);
}

function is_valid_custom_slug(string $slug): bool
{
    return (bool)preg_match('/^[a-zA-Z0-9_-]{3,32}$/', $slug) && !is_reserved_slug($slug);
}

function generate_short_code(PDO $pdo, int $length = 6): string
{
    $alphabet = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
    $maxIndex = strlen($alphabet) - 1;
    do {
        $code = '';
        for ($i = 0; $i < $length; $i++) {
            $code .= $alphabet[random_int(0, $maxIndex)];
        }
        $stmt = $pdo->prepare('SELECT id FROM short_urls WHERE short_code = ? LIMIT 1');
        $stmt->execute([$code]);
        $exists = $stmt->fetch();
    } while ($exists || is_reserved_slug($code));
    return $code;
}

function derive_url_title(string $url): string
{
    $host = parse_url($url, PHP_URL_HOST) ?: 'Link';
    $host = preg_replace('/^www\./i', '', $host);
    $path = trim((string)parse_url($url, PHP_URL_PATH), '/');
    if ($path !== '') {
        $segment = explode('/', $path)[0];
        return ucfirst($host) . ' · ' . substr($segment, 0, 40);
    }
    return ucfirst($host);
}

function parse_user_agent(string $ua): array
{
    $device = 'Desktop';
    if (preg_match('/tablet|ipad|playbook|silk/i', $ua)) {
        $device = 'Tablet';
    } elseif (preg_match('/mobile|iphone|ipod|android.*mobile|windows phone|blackberry/i', $ua)) {
        $device = 'Mobile';
    }

    $browser = 'Other';
    if (stripos($ua, 'Edg') !== false) {
        $browser = 'Edge';
    } elseif (stripos($ua, 'OPR') !== false || stripos($ua, 'Opera') !== false) {
        $browser = 'Opera';
    } elseif (stripos($ua, 'Chrome') !== false || stripos($ua, 'CriOS') !== false) {
        $browser = 'Chrome';
    } elseif (stripos($ua, 'Firefox') !== false || stripos($ua, 'FxiOS') !== false) {
        $browser = 'Firefox';
    } elseif (stripos($ua, 'Safari') !== false) {
        $browser = 'Safari';
    }

    return ['device' => $device, 'browser' => $browser];
}

function claim_guest_links(PDO $pdo, int $userId): void
{
    if (!empty($_SESSION['guest_links']) && is_array($_SESSION['guest_links'])) {
        $codes = array_values(array_filter($_SESSION['guest_links'], 'is_string'));
        if (!empty($codes)) {
            $placeholders = implode(',', array_fill(0, count($codes), '?'));
            $params = array_merge([$userId], $codes);
            $stmt = $pdo->prepare("UPDATE short_urls SET user_id = ? WHERE user_id IS NULL AND short_code IN ($placeholders)");
            $stmt->execute($params);
        }
        unset($_SESSION['guest_links']);
    }
}

function short_link_url(string $code): string
{
    return BASE_URL . '/' . $code;
}

function format_compact_number(int $num): string
{
    if ($num >= 1000000) {
        return round($num / 1000000, 1) . 'M';
    }
    if ($num >= 1000) {
        return round($num / 1000, 1) . 'K';
    }
    return number_format($num);
}

function json_response(array $data, int $status = 200): void
{
    http_response_code($status);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($data, JSON_UNESCAPED_SLASHES);
    exit;
}
```

---

### 6. `includes/header.php`

```php
<?php
$user = current_user();
$flash = get_flash();
$currentPage = basename($_SERVER['PHP_SELF']);
?>
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= e($pageTitle ?? APP_NAME . ' — Precision URL Shortener') ?></title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300..800;1,9..40,300..800&family=Mona+Sans:ital,wdth,wght@0,75..125,200..900;1,75..125,200..900&display=swap" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2.1.2/src/regular/style.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2.1.2/src/bold/style.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2.1.2/src/fill/style.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2.1.2/src/duotone/style.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        obsidian: '#050505',
                        carbon: '#0B0D0B',
                        surface: '#111411',
                        surfaceLight: '#171B16',
                        yellowgreen: {
                            DEFAULT: '#9ACD32',
                            neon: '#B4F03C',
                            soft: '#A7DC3A',
                            moss: '#6B8E23',
                            dark: '#23300E'
                        }
                    },
                    fontFamily: {
                        sans: ['"DM Sans"', 'sans-serif'],
                        display: ['"Mona Sans"', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
    <style>
        body {
            background-color: #050505;
            color: #F4F7F0;
            font-family: 'DM Sans', sans-serif;
            overflow-x: hidden;
        }
        .font-wide {
            font-family: 'Mona Sans', sans-serif;
            font-stretch: 125%;
            font-variation-settings: "wdth" 125;
        }
        .bg-grid-pattern {
            background-image:
                linear-gradient(to right, rgba(154, 205, 50, 0.05) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(154, 205, 50, 0.05) 1px, transparent 1px);
            background-size: 48px 48px;
        }
        .hero-spotlight {
            background: radial-gradient(circle at 50% 0%, rgba(154, 205, 50, 0.16) 0%, rgba(154, 205, 50, 0.03) 40%, transparent 70%);
        }
        .card-glow {
            box-shadow: 0 0 0 1px rgba(154, 205, 50, 0.14), 0 24px 60px -15px rgba(0, 0, 0, 0.9), 0 0 40px -12px rgba(154, 205, 50, 0.12);
        }
        .btn-yg {
            background: linear-gradient(135deg, #B4F03C 0%, #9ACD32 100%);
            color: #050505;
            transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .btn-yg:hover {
            box-shadow: 0 0 28px rgba(180, 240, 60, 0.4);
            transform: translateY(-1px);
        }
        .btn-yg:active {
            transform: translateY(0);
        }
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #050505;
        }
        ::-webkit-scrollbar-thumb {
            background: #1F261C;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #9ACD32;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-yellowgreen selection:text-obsidian relative">
    <div class="fixed inset-0 bg-grid-pattern pointer-events-none z-0"></div>
    <div class="fixed inset-0 hero-spotlight pointer-events-none z-0"></div>

    <header class="sticky top-0 z-40 border-b border-white/[0.07] bg-obsidian/80 backdrop-blur-xl">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <a href="<?= e(BASE_URL) ?>/index.php" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-yellowgreen/15 border border-yellowgreen/40 flex items-center justify-center text-yellowgreen-neon group-hover:bg-yellowgreen group-hover:text-obsidian transition-all duration-300 shadow-[0_0_20px_rgba(154,205,50,0.2)]">
                        <i class="ph-bold ph-lightning text-xl"></i>
                    </div>
                    <div class="flex items-baseline gap-2">
                        <span class="font-wide font-extrabold text-xl tracking-wider text-white">AXON</span>
                        <span class="hidden sm:inline-block text-[10px] font-wide font-bold uppercase tracking-widest px-2 py-0.5 rounded-full bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30">v2.0</span>
                    </div>
                </a>

                <nav class="hidden md:flex items-center gap-1.5 bg-surface/90 border border-white/[0.06] rounded-full px-2 py-1.5">
                    <a href="<?= e(BASE_URL) ?>/index.php" class="px-4 py-1.5 rounded-full text-sm font-medium transition-colors <?= $currentPage === 'index.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30' : 'text-zinc-400 hover:text-white' ?>">
                        Shortener
                    </a>
                    <?php if ($user): ?>
                        <a href="<?= e(BASE_URL) ?>/dashboard.php" class="px-4 py-1.5 rounded-full text-sm font-medium transition-colors <?= $currentPage === 'dashboard.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30' : 'text-zinc-400 hover:text-white' ?>">
                            Dashboard
                        </a>
                        <a href="<?= e(BASE_URL) ?>/analytics.php" class="px-4 py-1.5 rounded-full text-sm font-medium transition-colors <?= $currentPage === 'analytics.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30' : 'text-zinc-400 hover:text-white' ?>">
                            Analytics
                        </a>
                        <a href="<?= e(BASE_URL) ?>/profile.php" class="px-4 py-1.5 rounded-full text-sm font-medium transition-colors <?= $currentPage === 'profile.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30' : 'text-zinc-400 hover:text-white' ?>">
                            Settings
                        </a>
                    <?php endif; ?>
                </nav>

                <div class="hidden md:flex items-center gap-3">
                    <?php if ($user): ?>
                        <a href="<?= e(BASE_URL) ?>/profile.php" class="flex items-center gap-2.5 px-3 py-1.5 rounded-full bg-surface border border-white/[0.08] hover:border-yellowgreen/40 transition-colors">
                            <span class="w-7 h-7 rounded-full bg-yellowgreen/20 text-yellowgreen-neon font-wide font-bold text-xs flex items-center justify-center uppercase">
                                <?= e(substr($user['name'], 0, 1)) ?>
                            </span>
                            <span class="text-sm font-medium text-zinc-200 max-w-[120px] truncate"><?= e($user['name']) ?></span>
                        </a>
                        <a href="<?= e(BASE_URL) ?>/logout.php" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-400 hover:text-white hover:bg-white/[0.05] transition-colors" title="Sign out">
                            <i class="ph-bold ph-sign-out text-base"></i>
                            <span>Logout</span>
                        </a>
                    <?php else: ?>
                        <a href="<?= e(BASE_URL) ?>/login.php" class="px-4 py-2 rounded-xl text-sm font-medium text-zinc-300 hover:text-white hover:bg-white/[0.05] transition-colors">
                            Sign In
                        </a>
                        <a href="<?= e(BASE_URL) ?>/register.php" class="btn-yg inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-wide font-bold">
                            <span>Get Started</span>
                            <i class="ph-bold ph-arrow-right text-sm"></i>
                        </a>
                    <?php endif; ?>
                </div>

                <button id="mobileMenuBtn" type="button" class="md:hidden w-10 h-10 rounded-xl bg-surface border border-white/10 flex items-center justify-center text-zinc-200 hover:text-yellowgreen-neon">
                    <i class="ph-bold ph-list text-xl"></i>
                </button>
            </div>
        </div>

        <div id="mobileMenu" class="hidden md:hidden border-t border-white/[0.07] bg-carbon/95 backdrop-blur-xl px-4 py-4 space-y-2">
            <a href="<?= e(BASE_URL) ?>/index.php" class="flex items-center gap-3 px-4 py-2.5 rounded-xl text-sm font-medium <?= $currentPage === 'index.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon' : 'text-zinc-300 hover:bg-white/[0.05]' ?>">
                <i class="ph-bold ph-link"></i> Shortener
            </a>
            <?php if ($user): ?>
                <a href="<?= e(BASE_URL) ?>/dashboard.php" class="flex items-center gap-3 px-4 py-2.5 rounded-xl text-sm font-medium <?= $currentPage === 'dashboard.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon' : 'text-zinc-300 hover:bg-white/[0.05]' ?>">
                    <i class="ph-bold ph-squares-four"></i> Dashboard
                </a>
                <a href="<?= e(BASE_URL) ?>/analytics.php" class="flex items-center gap-3 px-4 py-2.5 rounded-xl text-sm font-medium <?= $currentPage === 'analytics.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon' : 'text-zinc-300 hover:bg-white/[0.05]' ?>">
                    <i class="ph-bold ph-chart-line-up"></i> Analytics
                </a>
                <a href="<?= e(BASE_URL) ?>/profile.php" class="flex items-center gap-3 px-4 py-2.5 rounded-xl text-sm font-medium <?= $currentPage === 'profile.php' ? 'bg-yellowgreen/15 text-yellowgreen-neon' : 'text-zinc-300 hover:bg-white/[0.05]' ?>">
                    <i class="ph-bold ph-gear"></i> Settings
                </a>
                <div class="pt-2 border-t border-white/[0.07]">
                    <a href="<?= e(BASE_URL) ?>/logout.php" class="flex items-center gap-3 px-4 py-2.5 rounded-xl text-sm font-medium text-red-400 hover:bg-red-500/10">
                        <i class="ph-bold ph-sign-out"></i> Logout (<?= e($user['name']) ?>)
                    </a>
                </div>
            <?php else: ?>
                <div class="pt-2 border-t border-white/[0.07] grid grid-cols-2 gap-2">
                    <a href="<?= e(BASE_URL) ?>/login.php" class="text-center px-4 py-2.5 rounded-xl text-sm font-medium border border-white/10 text-zinc-200">Sign In</a>
                    <a href="<?= e(BASE_URL) ?>/register.php" class="btn-yg text-center px-4 py-2.5 rounded-xl text-sm font-wide font-bold">Get Started</a>
                </div>
            <?php endif; ?>
        </div>
    </header>

    <?php if ($flash): ?>
        <div id="flashBanner" class="relative z-30 max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 mt-4">
            <div class="flex items-center justify-between gap-3 px-4 py-3 rounded-2xl border <?= $flash['type'] === 'success' ? 'bg-yellowgreen/10 border-yellowgreen/35 text-yellowgreen-neon' : 'bg-red-500/10 border-red-500/35 text-red-300' ?>">
                <div class="flex items-center gap-2.5 text-sm font-medium">
                    <i class="ph-fill <?= $flash['type'] === 'success' ? 'ph-check-circle' : 'ph-warning-circle' ?> text-lg"></i>
                    <span><?= e($flash['message']) ?></span>
                </div>
                <button onclick="this.parentElement.parentElement.remove()" class="opacity-70 hover:opacity-100">
                    <i class="ph-bold ph-x"></i>
                </button>
            </div>
        </div>
    <?php endif; ?>

    <main class="relative z-10 flex-1">
```

---

### 7. `includes/footer.php`

```php
    </main>

    <footer class="relative z-10 border-t border-white/[0.06] bg-carbon/60 backdrop-blur-md mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-lg bg-yellowgreen/15 border border-yellowgreen/30 flex items-center justify-center text-yellowgreen-neon">
                        <i class="ph-bold ph-lightning text-base"></i>
                    </div>
                    <div>
                        <span class="font-wide font-bold text-white tracking-wider">AXON</span>
                        <span class="text-xs text-zinc-500 ml-2">Precision Link Routing & Telemetry</span>
                    </div>
                </div>
                <div class="flex items-center gap-6 text-xs text-zinc-500">
                    <span class="inline-flex items-center gap-1.5">
                        <span class="w-2 h-2 rounded-full bg-yellowgreen-neon animate-pulse"></span>
                        All Systems Operational
                    </span>
                    <span>&copy; <?= date('Y') ?> AXON. Built with PHP & MySQL.</span>
                </div>
            </div>
        </div>
    </footer>

    <div id="toastContainer" class="fixed bottom-6 right-6 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <div id="qrModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md">
        <div class="w-full max-w-sm bg-surface border border-yellowgreen/25 rounded-3xl p-6 card-glow relative">
            <button type="button" onclick="closeQrModal()" class="absolute top-5 right-5 w-9 h-9 rounded-xl bg-white/[0.05] hover:bg-white/10 flex items-center justify-center text-zinc-400 hover:text-white transition-colors">
                <i class="ph-bold ph-x"></i>
            </button>
            <div class="flex items-center gap-2.5 mb-1">
                <i class="ph-duotone ph-qr-code text-yellowgreen-neon text-xl"></i>
                <h3 class="font-wide font-bold text-lg text-white">QR Code</h3>
            </div>
            <p id="qrModalUrl" class="text-xs text-zinc-400 truncate mb-5"></p>
            <div class="flex justify-center p-5 rounded-2xl bg-white mb-5">
                <div id="qrCodeCanvas"></div>
            </div>
            <button type="button" onclick="downloadQrCode()" class="btn-yg w-full py-3 rounded-xl font-wide font-bold text-sm inline-flex items-center justify-center gap-2">
                <i class="ph-bold ph-download-simple text-base"></i>
                <span>Download PNG</span>
            </button>
        </div>
    </div>

    <script>
        const mobileBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        if (mobileBtn && mobileMenu) {
            mobileBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            const isSuccess = type === 'success';
            toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl border text-sm font-medium shadow-2xl transition-all duration-300 translate-y-2 opacity-0 ${
                isSuccess
                    ? 'bg-surface border-yellowgreen/40 text-yellowgreen-neon'
                    : 'bg-surface border-red-500/40 text-red-300'
            }`;
            toast.innerHTML = `<i class="ph-fill ${isSuccess ? 'ph-check-circle' : 'ph-warning-circle'} text-lg"></i><span>${message}</span>`;
            container.appendChild(toast);
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });
            setTimeout(() => {
                toast.classList.add('translate-y-2', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function copyText(text, label = 'Short URL copied to clipboard') {
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(text).then(() => showToast(label));
            } else {
                const el = document.createElement('textarea');
                el.value = text;
                el.style.position = 'fixed';
                el.style.opacity = '0';
                document.body.appendChild(el);
                el.select();
                document.execCommand('copy');
                el.remove();
                showToast(label);
            }
        }

        let activeQrSlug = 'axon-qr';
        function openQrModal(url, slug = 'axon-qr') {
            activeQrSlug = slug;
            const modal = document.getElementById('qrModal');
            const target = document.getElementById('qrCodeCanvas');
            document.getElementById('qrModalUrl').textContent = url;
            target.innerHTML = '';
            new QRCode(target, {
                text: url,
                width: 200,
                height: 200,
                colorDark: '#050505',
                colorLight: '#ffffff',
                correctLevel: QRCode.CorrectLevel.H
            });
            modal.classList.remove('hidden');
        }

        function closeQrModal() {
            document.getElementById('qrModal').classList.add('hidden');
        }

        function downloadQrCode() {
            const canvas = document.querySelector('#qrCodeCanvas canvas');
            const img = document.querySelector('#qrCodeCanvas img');
            const link = document.createElement('a');
            link.download = `${activeQrSlug}-qr.png`;
            if (canvas) {
                link.href = canvas.toDataURL('image/png');
                link.click();
            } else if (img) {
                link.href = img.src;
                link.click();
            }
        }

        document.getElementById('qrModal')?.addEventListener('click', (e) => {
            if (e.target.id === 'qrModal') closeQrModal();
        });
    </script>
</body>
</html>
```

---

### 8. `index.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

$pdo = get_db();
$user = current_user();
$createdLink = null;
$formError = null;

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'shorten') {
    if (!verify_csrf($_POST['csrf_token'] ?? null)) {
        $formError = 'Security token mismatch. Please refresh and try again.';
    } else {
        $originalUrl = trim($_POST['original_url'] ?? '');
        $customAlias = trim($_POST['custom_alias'] ?? '');
        $title = trim($_POST['title'] ?? '');

        if ($originalUrl !== '' && !preg_match('~^https?://~i', $originalUrl)) {
            $originalUrl = 'https://' . $originalUrl;
        }

        if (!is_valid_url($originalUrl)) {
            $formError = 'Please enter a valid destination URL (including http:// or https://).';
        } elseif ($customAlias !== '' && !is_valid_custom_slug($customAlias)) {
            $formError = 'Custom alias must be 3–32 characters (letters, numbers, hyphens, underscores) and not reserved.';
        } else {
            $shortCode = $customAlias;
            if ($shortCode !== '') {
                $check = $pdo->prepare('SELECT id FROM short_urls WHERE short_code = ? LIMIT 1');
                $check->execute([$shortCode]);
                if ($check->fetch()) {
                    $formError = 'That custom alias is already taken. Try another one.';
                }
            } else {
                $shortCode = generate_short_code($pdo, 6);
            }

            if ($formError === null) {
                $resolvedTitle = $title !== '' ? mb_substr($title, 0, 180) : derive_url_title($originalUrl);
                $userId = $user ? (int)$user['id'] : null;

                $insert = $pdo->prepare('INSERT INTO short_urls (user_id, short_code, original_url, title) VALUES (?, ?, ?, ?)');
                $insert->execute([$userId, $shortCode, $originalUrl, $resolvedTitle]);

                $createdLink = [
                    'short_code' => $shortCode,
                    'short_url' => short_link_url($shortCode),
                    'original_url' => $originalUrl,
                    'title' => $resolvedTitle,
                ];

                if (!$user) {
                    $_SESSION['guest_links'] = $_SESSION['guest_links'] ?? [];
                    array_unshift($_SESSION['guest_links'], $shortCode);
                    $_SESSION['guest_links'] = array_slice(array_unique($_SESSION['guest_links']), 0, 5);
                }
            }
        }
    }
}

$statsStmt = $pdo->query('SELECT COUNT(*) AS total_links, COALESCE(SUM(clicks), 0) AS total_clicks FROM short_urls');
$globalStats = $statsStmt->fetch();
$usersCount = (int)$pdo->query('SELECT COUNT(*) FROM users')->fetchColumn();

$guestHistory = [];
if (!$user && !empty($_SESSION['guest_links'])) {
    $codes = $_SESSION['guest_links'];
    $placeholders = implode(',', array_fill(0, count($codes), '?'));
    $stmt = $pdo->prepare("SELECT short_code, original_url, title, clicks, created_at FROM short_urls WHERE short_code IN ($placeholders) ORDER BY created_at DESC");
    $stmt->execute($codes);
    $guestHistory = $stmt->fetchAll();
}

$pageTitle = 'AXON — Precision Black & YellowGreen URL Shortener';
require_once __DIR__ . '/includes/header.php';
?>

<section class="relative pt-14 pb-16 sm:pt-20 sm:pb-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="text-center max-w-4xl mx-auto mb-12">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-yellowgreen/10 border border-yellowgreen/30 text-yellowgreen-neon text-xs font-wide font-semibold uppercase tracking-widest mb-7">
            <i class="ph-fill ph-sparkle text-sm"></i>
            <span>Sub-10ms Edge Link Routing</span>
        </div>
        <h1 class="font-wide font-extrabold text-4xl sm:text-6xl lg:text-7xl tracking-tight text-white leading-[1.05] mb-6">
            Shorten Links.<br>
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-yellowgreen-neon via-yellowgreen to-[#D4FF6A]">Amplify Reach.</span>
        </h1>
        <p class="text-base sm:text-lg text-zinc-400 max-w-2xl mx-auto leading-relaxed">
            Transform sprawling URLs into razor-sharp, trackable short links with custom slugs, live device telemetry, expiration rules, and instant QR generation.
        </p>
    </div>

    <div class="max-w-3xl mx-auto">
        <div class="bg-surface/95 backdrop-blur-xl border border-yellowgreen/20 rounded-3xl p-5 sm:p-8 card-glow">
            <form method="POST" action="<?= e(BASE_URL) ?>/index.php" class="space-y-4">
                <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">
                <input type="hidden" name="action" value="shorten">

                <div>
                    <label for="original_url" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">
                        Destination URL
                    </label>
                    <div class="relative flex flex-col sm:flex-row gap-3">
                        <div class="relative flex-1">
                            <i class="ph-bold ph-link-simple absolute left-4 top-1/2 -translate-y-1/2 text-yellowgreen-neon text-lg"></i>
                            <input
                                type="text"
                                id="original_url"
                                name="original_url"
                                required
                                placeholder="https://example.com/your/very-long-campaign-url"
                                value="<?= e($_POST['original_url'] ?? '') ?>"
                                class="w-full pl-12 pr-4 py-4 rounded-2xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 transition-all text-sm sm:text-base"
                            >
                        </div>
                        <button type="submit" class="btn-yg px-7 py-4 rounded-2xl font-wide font-bold text-sm sm:text-base inline-flex items-center justify-center gap-2 shrink-0">
                            <i class="ph-bold ph-scissors text-lg"></i>
                            <span>Shorten URL</span>
                        </button>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                    <div>
                        <label for="custom_alias" class="block text-[11px] font-medium text-zinc-500 mb-1.5">
                            Custom Alias (Optional)
                        </label>
                        <div class="relative">
                            <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-500 text-xs font-mono">/</span>
                            <input
                                type="text"
                                id="custom_alias"
                                name="custom_alias"
                                maxlength="32"
                                placeholder="launch-2026"
                                value="<?= e($_POST['custom_alias'] ?? '') ?>"
                                class="w-full pl-7 pr-3.5 py-2.5 rounded-xl bg-obsidian/80 border border-white/[0.08] text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen/60 transition-all"
                            >
                        </div>
                    </div>
                    <div>
                        <label for="title" class="block text-[11px] font-medium text-zinc-500 mb-1.5">
                            Link Label (Optional)
                        </label>
                        <input
                            type="text"
                            id="title"
                            name="title"
                            maxlength="180"
                            placeholder="Product Launch Deck"
                            value="<?= e($_POST['title'] ?? '') ?>"
                            class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian/80 border border-white/[0.08] text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen/60 transition-all"
                        >
                    </div>
                </div>
            </form>

            <?php if ($formError): ?>
                <div class="mt-5 flex items-center gap-2.5 px-4 py-3 rounded-2xl bg-red-500/10 border border-red-500/30 text-red-300 text-sm">
                    <i class="ph-fill ph-warning-circle text-lg shrink-0"></i>
                    <span><?= e($formError) ?></span>
                </div>
            <?php endif; ?>

            <?php if ($createdLink): ?>
                <div class="mt-6 p-5 rounded-2xl bg-obsidian border border-yellowgreen/40 shadow-[0_0_30px_rgba(154,205,50,0.12)]">
                    <div class="flex items-center justify-between gap-2 mb-3">
                        <span class="inline-flex items-center gap-1.5 text-xs font-wide font-bold uppercase tracking-wider text-yellowgreen-neon">
                            <i class="ph-fill ph-check-circle text-base"></i>
                            Link Ready
                        </span>
                        <span class="text-xs text-zinc-500 truncate max-w-[220px]"><?= e($createdLink['title']) ?></span>
                    </div>
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <a href="<?= e($createdLink['short_url']) ?>" target="_blank" class="font-wide font-bold text-lg sm:text-xl text-white hover:text-yellowgreen-neon transition-colors break-all">
                            <?= e($createdLink['short_url']) ?>
                        </a>
                        <div class="flex items-center gap-2 shrink-0">
                            <button type="button" onclick="copyText('<?= e($createdLink['short_url']) ?>')" class="btn-yg px-4 py-2 rounded-xl text-xs font-wide font-bold inline-flex items-center gap-1.5">
                                <i class="ph-bold ph-copy"></i>
                                <span>Copy</span>
                            </button>
                            <button type="button" onclick="openQrModal('<?= e($createdLink['short_url']) ?>', '<?= e($createdLink['short_code']) ?>')" class="px-3.5 py-2 rounded-xl bg-surfaceLight border border-white/10 hover:border-yellowgreen/50 text-zinc-200 hover:text-yellowgreen-neon text-xs font-medium inline-flex items-center gap-1.5 transition-colors">
                                <i class="ph-bold ph-qr-code"></i>
                                <span>QR</span>
                            </button>
                        </div>
                    </div>
                    <p class="mt-2.5 text-xs text-zinc-500 truncate">
                        Target: <?= e($createdLink['original_url']) ?>
                    </p>
                    <?php if (!$user): ?>
                        <div class="mt-4 pt-3 border-t border-white/[0.07] flex items-center justify-between gap-3 text-xs">
                            <span class="text-zinc-400">Want permanent analytics & link controls?</span>
                            <a href="<?= e(BASE_URL) ?>/register.php" class="text-yellowgreen-neon font-semibold hover:underline inline-flex items-center gap-1">
                                Claim this link <i class="ph-bold ph-arrow-right"></i>
                            </a>
                        </div>
                    <?php endif; ?>
                </div>
            <?php endif; ?>
        </div>

        <?php if (!empty($guestHistory)): ?>
            <div class="mt-6 bg-surface/70 border border-white/[0.07] rounded-2xl p-4 sm:p-5">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-wide font-bold uppercase tracking-wider text-zinc-400">Recent Session Links</span>
                    <a href="<?= e(BASE_URL) ?>/register.php" class="text-xs text-yellowgreen-neon hover:underline">Save permanently &rarr;</a>
                </div>
                <div class="space-y-2.5">
                    <?php foreach ($guestHistory as $item): ?>
                        <?php $sUrl = short_link_url($item['short_code']); ?>
                        <div class="flex items-center justify-between gap-3 px-3.5 py-2.5 rounded-xl bg-obsidian/80 border border-white/[0.06]">
                            <div class="min-w-0">
                                <a href="<?= e($sUrl) ?>" target="_blank" class="text-sm font-semibold text-yellowgreen-neon hover:underline block truncate"><?= e($sUrl) ?></a>
                                <span class="text-xs text-zinc-500 block truncate"><?= e($item['original_url']) ?></span>
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                <span class="text-xs text-zinc-400 px-2 py-1 rounded-lg bg-surface"><?= (int)$item['clicks'] ?> clicks</span>
                                <button type="button" onclick="copyText('<?= e($sUrl) ?>')" class="w-8 h-8 rounded-lg bg-surface hover:bg-yellowgreen hover:text-obsidian text-zinc-300 flex items-center justify-center transition-colors">
                                    <i class="ph-bold ph-copy text-sm"></i>
                                </button>
                            </div>
                        </div>
                    <?php endforeach; ?>
                </div>
            </div>
        <?php endif; ?>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-4xl mx-auto mt-14">
        <div class="bg-surface/80 border border-white/[0.07] rounded-2xl p-6 text-center hover:border-yellowgreen/30 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-yellowgreen/10 text-yellowgreen-neon flex items-center justify-center mx-auto mb-3">
                <i class="ph-duotone ph-link text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= e(format_compact_number((int)$globalStats['total_links'])) ?></div>
            <div class="text-xs uppercase tracking-wider text-zinc-500 mt-1">Links Shortened</div>
        </div>
        <div class="bg-surface/80 border border-white/[0.07] rounded-2xl p-6 text-center hover:border-yellowgreen/30 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-yellowgreen/10 text-yellowgreen-neon flex items-center justify-center mx-auto mb-3">
                <i class="ph-duotone ph-cursor-click text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= e(format_compact_number((int)$globalStats['total_clicks'])) ?></div>
            <div class="text-xs uppercase tracking-wider text-zinc-500 mt-1">Clicks Routed</div>
        </div>
        <div class="bg-surface/80 border border-white/[0.07] rounded-2xl p-6 text-center hover:border-yellowgreen/30 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-yellowgreen/10 text-yellowgreen-neon flex items-center justify-center mx-auto mb-3">
                <i class="ph-duotone ph-users-three text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= e(format_compact_number($usersCount)) ?></div>
            <div class="text-xs uppercase tracking-wider text-zinc-500 mt-1">Active Creators</div>
        </div>
    </div>
</section>

<section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
        <div>
            <span class="text-xs font-wide font-bold uppercase tracking-widest text-yellowgreen-neon">Architecture</span>
            <h2 class="font-wide font-extrabold text-2xl sm:text-4xl text-white mt-2">Built for Speed & Clarity</h2>
        </div>
        <p class="text-sm text-zinc-400 max-w-md">Every redirect is backed by indexed MySQL lookups and real-time click intelligence.</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
        <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6 hover:border-yellowgreen/40 transition-all group">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/25 text-yellowgreen-neon flex items-center justify-center mb-5 group-hover:scale-105 transition-transform">
                <i class="ph-duotone ph-lightning text-2xl"></i>
            </div>
            <h3 class="font-wide font-bold text-lg text-white mb-2">Instant Redirects</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">Indexed Base62 short codes resolve in milliseconds with clean HTTP routing.</p>
        </div>

        <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6 hover:border-yellowgreen/40 transition-all group">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/25 text-yellowgreen-neon flex items-center justify-center mb-5 group-hover:scale-105 transition-transform">
                <i class="ph-duotone ph-chart-bar text-2xl"></i>
            </div>
            <h3 class="font-wide font-bold text-lg text-white mb-2">Live Telemetry</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">Track daily click velocity, device types, browsers, and top traffic referrers.</p>
        </div>

        <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6 hover:border-yellowgreen/40 transition-all group">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/25 text-yellowgreen-neon flex items-center justify-center mb-5 group-hover:scale-105 transition-transform">
                <i class="ph-duotone ph-sliders text-2xl"></i>
            </div>
            <h3 class="font-wide font-bold text-lg text-white mb-2">Full Link Control</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">Pause, resume, edit destinations, or schedule automatic link expiration anytime.</p>
        </div>

        <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6 hover:border-yellowgreen/40 transition-all group">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/25 text-yellowgreen-neon flex items-center justify-center mb-5 group-hover:scale-105 transition-transform">
                <i class="ph-duotone ph-qr-code text-2xl"></i>
            </div>
            <h3 class="font-wide font-bold text-lg text-white mb-2">Instant QR Codes</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">Generate and download crisp high-contrast PNG QR codes for every link you shorten.</p>
        </div>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 9. `register.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

if (is_logged_in()) {
    header('Location: ' . BASE_URL . '/dashboard.php');
    exit;
}

$pdo = get_db();
$errors = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!verify_csrf($_POST['csrf_token'] ?? null)) {
        $errors[] = 'Security validation failed. Please refresh the page.';
    } else {
        $name = trim($_POST['name'] ?? '');
        $email = strtolower(trim($_POST['email'] ?? ''));
        $password = $_POST['password'] ?? '';
        $confirm = $_POST['password_confirm'] ?? '';

        if (mb_strlen($name) < 2 || mb_strlen($name) > 100) {
            $errors[] = 'Name must be between 2 and 100 characters.';
        }
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Please provide a valid email address.';
        }
        if (strlen($password) < 8) {
            $errors[] = 'Password must be at least 8 characters long.';
        }
        if ($password !== $confirm) {
            $errors[] = 'Passwords do not match.';
        }

        if (empty($errors)) {
            $stmt = $pdo->prepare('SELECT id FROM users WHERE email = ? LIMIT 1');
            $stmt->execute([$email]);
            if ($stmt->fetch()) {
                $errors[] = 'An account with this email already exists.';
            } else {
                $hash = password_hash($password, PASSWORD_BCRYPT);
                $insert = $pdo->prepare('INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)');
                $insert->execute([$name, $email, $hash]);
                $userId = (int)$pdo->lastInsertId();

                session_regenerate_id(true);
                $_SESSION['user_id'] = $userId;
                claim_guest_links($pdo, $userId);

                set_flash('success', 'Welcome to AXON! Your workspace is ready.');
                header('Location: ' . BASE_URL . '/dashboard.php');
                exit;
            }
        }
    }
}

$pageTitle = 'Create Account — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-md mx-auto px-4 py-14 sm:py-20">
    <div class="bg-surface/95 backdrop-blur-xl border border-yellowgreen/20 rounded-3xl p-7 sm:p-9 card-glow">
        <div class="text-center mb-8">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/15 border border-yellowgreen/35 text-yellowgreen-neon flex items-center justify-center mx-auto mb-4">
                <i class="ph-bold ph-user-plus text-2xl"></i>
            </div>
            <h1 class="font-wide font-extrabold text-2xl sm:text-3xl text-white">Create Account</h1>
            <p class="text-sm text-zinc-400 mt-1.5">Start managing branded short links & analytics</p>
        </div>

        <?php if (!empty($errors)): ?>
            <div class="mb-6 p-4 rounded-2xl bg-red-500/10 border border-red-500/30 text-red-300 text-sm space-y-1">
                <?php foreach ($errors as $error): ?>
                    <div class="flex items-center gap-2">
                        <i class="ph-fill ph-warning-circle shrink-0"></i>
                        <span><?= e($error) ?></span>
                    </div>
                <?php endforeach; ?>
            </div>
        <?php endif; ?>

        <form method="POST" action="<?= e(BASE_URL) ?>/register.php" class="space-y-4">
            <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">

            <div>
                <label for="name" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Full Name</label>
                <div class="relative">
                    <i class="ph-bold ph-user absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="text" id="name" name="name" required value="<?= e($_POST['name'] ?? '') ?>" placeholder="Alex Mercer" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <div>
                <label for="email" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Email Address</label>
                <div class="relative">
                    <i class="ph-bold ph-envelope-simple absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="email" id="email" name="email" required value="<?= e($_POST['email'] ?? '') ?>" placeholder="alex@company.com" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <div>
                <label for="password" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Password</label>
                <div class="relative">
                    <i class="ph-bold ph-lock-key absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="password" id="password" name="password" required minlength="8" placeholder="Minimum 8 characters" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <div>
                <label for="password_confirm" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Confirm Password</label>
                <div class="relative">
                    <i class="ph-bold ph-shield-check absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="password" id="password_confirm" name="password_confirm" required minlength="8" placeholder="Re-enter password" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <button type="submit" class="btn-yg w-full py-3.5 rounded-xl font-wide font-bold text-sm mt-2 inline-flex items-center justify-center gap-2">
                <span>Create Workspace</span>
                <i class="ph-bold ph-arrow-right"></i>
            </button>
        </form>

        <p class="text-center text-sm text-zinc-400 mt-6">
            Already have an account?
            <a href="<?= e(BASE_URL) ?>/login.php" class="text-yellowgreen-neon font-semibold hover:underline">Sign In</a>
        </p>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 10. `login.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

if (is_logged_in()) {
    header('Location: ' . BASE_URL . '/dashboard.php');
    exit;
}

$pdo = get_db();
$error = null;

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!verify_csrf($_POST['csrf_token'] ?? null)) {
        $error = 'Security token mismatch. Please try again.';
    } else {
        $email = strtolower(trim($_POST['email'] ?? ''));
        $password = $_POST['password'] ?? '';

        $stmt = $pdo->prepare('SELECT id, name, password_hash FROM users WHERE email = ? LIMIT 1');
        $stmt->execute([$email]);
        $user = $stmt->fetch();

        if ($user && password_verify($password, $user['password_hash'])) {
            session_regenerate_id(true);
            $_SESSION['user_id'] = (int)$user['id'];
            claim_guest_links($pdo, (int)$user['id']);

            set_flash('success', 'Welcome back, ' . $user['name'] . '.');
            header('Location: ' . BASE_URL . '/dashboard.php');
            exit;
        }
        $error = 'Invalid email or password.';
    }
}

$pageTitle = 'Sign In — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-md mx-auto px-4 py-14 sm:py-24">
    <div class="bg-surface/95 backdrop-blur-xl border border-yellowgreen/20 rounded-3xl p-7 sm:p-9 card-glow">
        <div class="text-center mb-8">
            <div class="w-12 h-12 rounded-2xl bg-yellowgreen/15 border border-yellowgreen/35 text-yellowgreen-neon flex items-center justify-center mx-auto mb-4">
                <i class="ph-bold ph-sign-in text-2xl"></i>
            </div>
            <h1 class="font-wide font-extrabold text-2xl sm:text-3xl text-white">Welcome Back</h1>
            <p class="text-sm text-zinc-400 mt-1.5">Access your AXON short link dashboard</p>
        </div>

        <?php if ($error): ?>
            <div class="mb-6 flex items-center gap-2.5 px-4 py-3 rounded-2xl bg-red-500/10 border border-red-500/30 text-red-300 text-sm">
                <i class="ph-fill ph-warning-circle text-lg shrink-0"></i>
                <span><?= e($error) ?></span>
            </div>
        <?php endif; ?>

        <form method="POST" action="<?= e(BASE_URL) ?>/login.php" class="space-y-4">
            <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">

            <div>
                <label for="email" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Email Address</label>
                <div class="relative">
                    <i class="ph-bold ph-envelope-simple absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="email" id="email" name="email" required value="<?= e($_POST['email'] ?? '') ?>" placeholder="alex@company.com" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <div>
                <label for="password" class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-2">Password</label>
                <div class="relative">
                    <i class="ph-bold ph-lock-key absolute left-4 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                    <input type="password" id="password" name="password" required placeholder="Enter your password" class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-obsidian border border-white/10 text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen focus:ring-2 focus:ring-yellowgreen/20 text-sm">
                </div>
            </div>

            <button type="submit" class="btn-yg w-full py-3.5 rounded-xl font-wide font-bold text-sm mt-2 inline-flex items-center justify-center gap-2">
                <span>Sign In</span>
                <i class="ph-bold ph-arrow-right"></i>
            </button>
        </form>

        <p class="text-center text-sm text-zinc-400 mt-6">
            New to AXON?
            <a href="<?= e(BASE_URL) ?>/register.php" class="text-yellowgreen-neon font-semibold hover:underline">Create an account</a>
        </p>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 11. `logout.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

$_SESSION = [];
if (ini_get('session.use_cookies')) {
    $params = session_get_cookie_params();
    setcookie(session_name(), '', time() - 42000, $params['path'], $params['domain'], $params['secure'], $params['httponly']);
}
session_destroy();

session_start();
set_flash('success', 'You have been signed out.');
header('Location: ' . BASE_URL . '/login.php');
exit;
```

---

### 12. `api.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    json_response(['ok' => false, 'error' => 'Method not allowed'], 405);
}

$user = current_user();
if (!$user) {
    json_response(['ok' => false, 'error' => 'Unauthorized'], 401);
}

$raw = file_get_contents('php://input');
$payload = json_decode($raw, true);
if (!is_array($payload)) {
    $payload = $_POST;
}

if (!verify_csrf($payload['csrf_token'] ?? null)) {
    json_response(['ok' => false, 'error' => 'Invalid CSRF token'], 403);
}

$pdo = get_db();
$action = $payload['action'] ?? '';
$linkId = (int)($payload['id'] ?? 0);
$userId = (int)$user['id'];

if ($action === 'toggle') {
    $stmt = $pdo->prepare('SELECT id, is_active FROM short_urls WHERE id = ? AND user_id = ? LIMIT 1');
    $stmt->execute([$linkId, $userId]);
    $link = $stmt->fetch();
    if (!$link) {
        json_response(['ok' => false, 'error' => 'Link not found'], 404);
    }
    $newState = $link['is_active'] ? 0 : 1;
    $upd = $pdo->prepare('UPDATE short_urls SET is_active = ? WHERE id = ? AND user_id = ?');
    $upd->execute([$newState, $linkId, $userId]);
    json_response(['ok' => true, 'is_active' => $newState]);
}

if ($action === 'edit') {
    $title = trim($payload['title'] ?? '');
    $originalUrl = trim($payload['original_url'] ?? '');
    $expiresAtRaw = trim($payload['expires_at'] ?? '');

    if ($originalUrl !== '' && !preg_match('~^https?://~i', $originalUrl)) {
        $originalUrl = 'https://' . $originalUrl;
    }
    if (!is_valid_url($originalUrl)) {
        json_response(['ok' => false, 'error' => 'Invalid destination URL'], 422);
    }

    $expiresAt = null;
    if ($expiresAtRaw !== '') {
        $ts = strtotime($expiresAtRaw);
        if ($ts === false) {
            json_response(['ok' => false, 'error' => 'Invalid expiration date'], 422);
        }
        $expiresAt = date('Y-m-d H:i:s', $ts);
    }

    $resolvedTitle = $title !== '' ? mb_substr($title, 0, 180) : derive_url_title($originalUrl);
    $upd = $pdo->prepare('UPDATE short_urls SET title = ?, original_url = ?, expires_at = ? WHERE id = ? AND user_id = ?');
    $upd->execute([$resolvedTitle, $originalUrl, $expiresAt, $linkId, $userId]);

    if ($upd->rowCount() === 0) {
        $check = $pdo->prepare('SELECT id FROM short_urls WHERE id = ? AND user_id = ?');
        $check->execute([$linkId, $userId]);
        if (!$check->fetch()) {
            json_response(['ok' => false, 'error' => 'Link not found'], 404);
        }
    }

    json_response([
        'ok' => true,
        'title' => $resolvedTitle,
        'original_url' => $originalUrl,
        'expires_at' => $expiresAt
    ]);
}

if ($action === 'delete') {
    $del = $pdo->prepare('DELETE FROM short_urls WHERE id = ? AND user_id = ?');
    $del->execute([$linkId, $userId]);
    if ($del->rowCount() === 0) {
        json_response(['ok' => false, 'error' => 'Link not found'], 404);
    }
    json_response(['ok' => true]);
}

json_response(['ok' => false, 'error' => 'Unknown action'], 400);
```

---

### 13. `dashboard.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

require_auth();
$pdo = get_db();
$user = current_user();
$userId = (int)$user['id'];

if ($_SERVER['REQUEST_METHOD'] === 'POST' && ($_POST['action'] ?? '') === 'create') {
    if (!verify_csrf($_POST['csrf_token'] ?? null)) {
        set_flash('error', 'Security verification failed.');
    } else {
        $originalUrl = trim($_POST['original_url'] ?? '');
        $customAlias = trim($_POST['custom_alias'] ?? '');
        $title = trim($_POST['title'] ?? '');
        $expiresAtRaw = trim($_POST['expires_at'] ?? '');

        if ($originalUrl !== '' && !preg_match('~^https?://~i', $originalUrl)) {
            $originalUrl = 'https://' . $originalUrl;
        }

        if (!is_valid_url($originalUrl)) {
            set_flash('error', 'Please enter a valid destination URL.');
        } elseif ($customAlias !== '' && !is_valid_custom_slug($customAlias)) {
            set_flash('error', 'Custom alias must be 3–32 characters (letters, numbers, -, _) and not reserved.');
        } else {
            $expiresAt = null;
            if ($expiresAtRaw !== '') {
                $ts = strtotime($expiresAtRaw);
                if ($ts !== false) {
                    $expiresAt = date('Y-m-d H:i:s', $ts);
                }
            }

            $shortCode = $customAlias;
            $duplicate = false;
            if ($shortCode !== '') {
                $chk = $pdo->prepare('SELECT id FROM short_urls WHERE short_code = ? LIMIT 1');
                $chk->execute([$shortCode]);
                if ($chk->fetch()) {
                    $duplicate = true;
                }
            } else {
                $shortCode = generate_short_code($pdo, 6);
            }

            if ($duplicate) {
                set_flash('error', 'That custom alias is already in use.');
            } else {
                $resolvedTitle = $title !== '' ? mb_substr($title, 0, 180) : derive_url_title($originalUrl);
                $ins = $pdo->prepare('INSERT INTO short_urls (user_id, short_code, original_url, title, expires_at) VALUES (?, ?, ?, ?, ?)');
                $ins->execute([$userId, $shortCode, $originalUrl, $resolvedTitle, $expiresAt]);
                set_flash('success', 'Short URL created: ' . short_link_url($shortCode));
            }
        }
    }
    header('Location: ' . BASE_URL . '/dashboard.php');
    exit;
}

$search = trim($_GET['q'] ?? '');
$statusFilter = $_GET['status'] ?? 'all';
$page = max(1, (int)($_GET['page'] ?? 1));
$perPage = 10;
$offset = ($page - 1) * $perPage;

$where = ['user_id = ?'];
$params = [$userId];

if ($search !== '') {
    $where[] = '(short_code LIKE ? OR original_url LIKE ? OR title LIKE ?)';
    $term = '%' . $search . '%';
    $params[] = $term;
    $params[] = $term;
    $params[] = $term;
}

if ($statusFilter === 'active') {
    $where[] = 'is_active = 1';
} elseif ($statusFilter === 'paused') {
    $where[] = 'is_active = 0';
}

$whereSql = implode(' AND ', $where);

$countStmt = $pdo->prepare("SELECT COUNT(*) FROM short_urls WHERE $whereSql");
$countStmt->execute($params);
$totalFiltered = (int)$countStmt->fetchColumn();
$totalPages = max(1, (int)ceil($totalFiltered / $perPage));

$listStmt = $pdo->prepare("SELECT * FROM short_urls WHERE $whereSql ORDER BY created_at DESC LIMIT $perPage OFFSET $offset");
$listStmt->execute($params);
$links = $listStmt->fetchAll();

$kpiStmt = $pdo->prepare('SELECT COUNT(*) AS total_links, COALESCE(SUM(clicks), 0) AS total_clicks, SUM(CASE WHEN is_active = 1 THEN 1 ELSE 0 END) AS active_links FROM short_urls WHERE user_id = ?');
$kpiStmt->execute([$userId]);
$kpis = $kpiStmt->fetch();

$topStmt = $pdo->prepare('SELECT short_code, clicks FROM short_urls WHERE user_id = ? ORDER BY clicks DESC LIMIT 1');
$topStmt->execute([$userId]);
$topLink = $topStmt->fetch();

$pageTitle = 'Dashboard — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
        <div>
            <h1 class="font-wide font-extrabold text-2xl sm:text-3xl text-white">Link Workspace</h1>
            <p class="text-sm text-zinc-400 mt-1">Create, configure, and monitor your short URLs in real time.</p>
        </div>
        <a href="<?= e(BASE_URL) ?>/analytics.php" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-surface border border-yellowgreen/30 text-yellowgreen-neon hover:bg-yellowgreen/10 text-sm font-semibold transition-colors self-start md:self-auto">
            <i class="ph-bold ph-chart-line-up"></i>
            <span>Full Analytics</span>
        </a>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
        <div class="bg-surface/90 border border-white/[0.07] rounded-2xl p-5">
            <div class="flex items-center justify-between text-zinc-400 text-xs uppercase tracking-wider mb-3">
                <span>Total Links</span>
                <i class="ph-duotone ph-link text-yellowgreen-neon text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= number_format((int)$kpis['total_links']) ?></div>
        </div>
        <div class="bg-surface/90 border border-white/[0.07] rounded-2xl p-5">
            <div class="flex items-center justify-between text-zinc-400 text-xs uppercase tracking-wider mb-3">
                <span>Total Clicks</span>
                <i class="ph-duotone ph-cursor-click text-yellowgreen-neon text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= number_format((int)$kpis['total_clicks']) ?></div>
        </div>
        <div class="bg-surface/90 border border-white/[0.07] rounded-2xl p-5">
            <div class="flex items-center justify-between text-zinc-400 text-xs uppercase tracking-wider mb-3">
                <span>Active Links</span>
                <i class="ph-duotone ph-check-circle text-yellowgreen-neon text-xl"></i>
            </div>
            <div class="font-wide font-extrabold text-3xl text-white"><?= number_format((int)$kpis['active_links']) ?></div>
        </div>
        <div class="bg-surface/90 border border-white/[0.07] rounded-2xl p-5">
            <div class="flex items-center justify-between text-zinc-400 text-xs uppercase tracking-wider mb-3">
                <span>Top Link</span>
                <i class="ph-duotone ph-trophy text-yellowgreen-neon text-xl"></i>
            </div>
            <?php if ($topLink): ?>
                <div class="font-wide font-bold text-lg text-yellowgreen-neon truncate">/<?= e($topLink['short_code']) ?></div>
                <div class="text-xs text-zinc-500 mt-0.5"><?= number_format((int)$topLink['clicks']) ?> clicks</div>
            <?php else: ?>
                <div class="font-wide font-bold text-lg text-zinc-500">—</div>
            <?php endif; ?>
        </div>
    </div>

    <div class="bg-surface/95 border border-yellowgreen/20 rounded-3xl p-5 sm:p-6 mb-8 card-glow">
        <div class="flex items-center gap-2 mb-4">
            <i class="ph-bold ph-plus-circle text-yellowgreen-neon text-lg"></i>
            <h2 class="font-wide font-bold text-base text-white">Create Short URL</h2>
        </div>
        <form method="POST" action="<?= e(BASE_URL) ?>/dashboard.php" class="grid grid-cols-1 md:grid-cols-12 gap-3">
            <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">
            <input type="hidden" name="action" value="create">

            <div class="md:col-span-5">
                <input type="text" name="original_url" required placeholder="https://destination-url.com/path" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen">
            </div>
            <div class="md:col-span-2">
                <input type="text" name="custom_alias" maxlength="32" placeholder="Alias (optional)" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen">
            </div>
            <div class="md:col-span-2">
                <input type="text" name="title" maxlength="180" placeholder="Title (optional)" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen">
            </div>
            <div class="md:col-span-2">
                <input type="datetime-local" name="expires_at" title="Expiration Date (Optional)" class="w-full px-3 py-3 rounded-xl bg-obsidian border border-white/10 text-xs text-zinc-300 focus:outline-none focus:border-yellowgreen">
            </div>
            <div class="md:col-span-1">
                <button type="submit" class="btn-yg w-full h-full py-3 rounded-xl font-wide font-bold text-sm flex items-center justify-center gap-1">
                    <i class="ph-bold ph-plus"></i>
                    <span class="md:hidden">Create</span>
                </button>
            </div>
        </form>
    </div>

    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
        <form method="GET" action="<?= e(BASE_URL) ?>/dashboard.php" class="flex flex-1 max-w-md gap-2">
            <div class="relative flex-1">
                <i class="ph-bold ph-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-500"></i>
                <input type="text" name="q" value="<?= e($search) ?>" placeholder="Search slug, title, or URL..." class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-surface border border-white/10 text-sm text-white placeholder-zinc-600 focus:outline-none focus:border-yellowgreen">
            </div>
            <input type="hidden" name="status" value="<?= e($statusFilter) ?>">
            <button type="submit" class="px-4 py-2.5 rounded-xl bg-surface border border-white/10 hover:border-yellowgreen/40 text-sm text-zinc-200">Search</button>
        </form>

        <div class="flex items-center gap-1.5 bg-surface border border-white/[0.07] rounded-xl p-1 self-start">
            <a href="<?= e(BASE_URL) ?>/dashboard.php?status=all&q=<?= e(urlencode($search)) ?>" class="px-3.5 py-1.5 rounded-lg text-xs font-medium <?= $statusFilter === 'all' ? 'bg-yellowgreen text-obsidian font-bold' : 'text-zinc-400 hover:text-white' ?>">All</a>
            <a href="<?= e(BASE_URL) ?>/dashboard.php?status=active&q=<?= e(urlencode($search)) ?>" class="px-3.5 py-1.5 rounded-lg text-xs font-medium <?= $statusFilter === 'active' ? 'bg-yellowgreen text-obsidian font-bold' : 'text-zinc-400 hover:text-white' ?>">Active</a>
            <a href="<?= e(BASE_URL) ?>/dashboard.php?status=paused&q=<?= e(urlencode($search)) ?>" class="px-3.5 py-1.5 rounded-lg text-xs font-medium <?= $statusFilter === 'paused' ? 'bg-yellowgreen text-obsidian font-bold' : 'text-zinc-400 hover:text-white' ?>">Paused</a>
        </div>
    </div>

    <?php if (empty($links)): ?>
        <div class="bg-surface/70 border border-white/[0.07] rounded-3xl p-12 text-center">
            <div class="w-14 h-14 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/25 text-yellowgreen-neon flex items-center justify-center mx-auto mb-4">
                <i class="ph-duotone ph-link-break text-3xl"></i>
            </div>
            <h3 class="font-wide font-bold text-lg text-white mb-1">No links found</h3>
            <p class="text-sm text-zinc-400">Create your first short link above to start tracking clicks and telemetry.</p>
        </div>
    <?php else: ?>
        <div class="space-y-3" id="linksList">
            <?php foreach ($links as $link): ?>
                <?php
                $shortUrl = short_link_url($link['short_code']);
                $isExpired = !empty($link['expires_at']) && strtotime($link['expires_at']) < time();
                ?>
                <div class="bg-surface/90 border border-white/[0.07] hover:border-yellowgreen/30 rounded-2xl p-4 sm:p-5 transition-all" id="link-row-<?= (int)$link['id'] ?>">
                    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                        <div class="min-w-0 flex-1">
                            <div class="flex flex-wrap items-center gap-2.5 mb-1.5">
                                <span class="font-semibold text-sm text-white truncate max-w-xs" id="link-title-<?= (int)$link['id'] ?>"><?= e($link['title'] ?: $link['short_code']) ?></span>
                                <span id="status-badge-<?= (int)$link['id'] ?>" class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-semibold <?= $link['is_active'] ? 'bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30' : 'bg-zinc-800 text-zinc-400 border border-white/10' ?>">
                                    <span class="w-1.5 h-1.5 rounded-full <?= $link['is_active'] ? 'bg-yellowgreen-neon' : 'bg-zinc-500' ?>"></span>
                                    <?= $link['is_active'] ? 'Active' : 'Paused' ?>
                                </span>
                                <?php if ($isExpired): ?>
                                    <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-red-500/15 text-red-300 border border-red-500/30">Expired</span>
                                <?php elseif (!empty($link['expires_at'])): ?>
                                    <span class="px-2.5 py-0.5 rounded-full text-[11px] text-zinc-400 bg-obsidian border border-white/10">Exp: <?= e(date('M j, Y', strtotime($link['expires_at']))) ?></span>
                                <?php endif; ?>
                            </div>

                            <div class="flex items-center gap-2 mb-1">
                                <a href="<?= e($shortUrl) ?>" target="_blank" class="font-wide font-bold text-base text-yellowgreen-neon hover:underline truncate"><?= e($shortUrl) ?></a>
                                <button type="button" onclick="copyText('<?= e($shortUrl) ?>')" class="text-zinc-500 hover:text-yellowgreen-neon transition-colors" title="Copy short URL">
                                    <i class="ph-bold ph-copy text-sm"></i>
                                </button>
                            </div>

                            <p class="text-xs text-zinc-500 truncate" id="link-url-<?= (int)$link['id'] ?>"><?= e($link['original_url']) ?></p>
                        </div>

                        <div class="flex flex-wrap items-center gap-2 sm:gap-3 shrink-0">
                            <div class="px-3.5 py-2 rounded-xl bg-obsidian border border-white/[0.06] flex items-center gap-2">
                                <i class="ph-duotone ph-cursor-click text-yellowgreen-neon"></i>
                                <span class="font-wide font-bold text-sm text-white"><?= number_format((int)$link['clicks']) ?></span>
                                <span class="text-xs text-zinc-500">clicks</span>
                            </div>

                            <button type="button" onclick="openQrModal('<?= e($shortUrl) ?>', '<?= e($link['short_code']) ?>')" class="w-9 h-9 rounded-xl bg-obsidian border border-white/10 hover:border-yellowgreen/50 text-zinc-300 hover:text-yellowgreen-neon flex items-center justify-center transition-colors" title="QR Code">
                                <i class="ph-bold ph-qr-code"></i>
                            </button>

                            <a href="<?= e(BASE_URL) ?>/analytics.php?id=<?= (int)$link['id'] ?>" class="w-9 h-9 rounded-xl bg-obsidian border border-white/10 hover:border-yellowgreen/50 text-zinc-300 hover:text-yellowgreen-neon flex items-center justify-center transition-colors" title="Analytics">
                                <i class="ph-bold ph-chart-bar"></i>
                            </a>

                            <button type="button" onclick="toggleLinkStatus(<?= (int)$link['id'] ?>)" class="w-9 h-9 rounded-xl bg-obsidian border border-white/10 hover:border-yellowgreen/50 text-zinc-300 hover:text-yellowgreen-neon flex items-center justify-center transition-colors" title="Pause / Resume">
                                <i class="ph-bold <?= $link['is_active'] ? 'ph-pause' : 'ph-play' ?>" id="toggle-icon-<?= (int)$link['id'] ?>"></i>
                            </button>

                            <button type="button" onclick='openEditModal(<?= (int)$link['id'] ?>, <?= json_encode($link['title'] ?? '') ?>, <?= json_encode($link['original_url']) ?>, <?= json_encode(!empty($link['expires_at']) ? date('Y-m-d\TH:i', strtotime($link['expires_at'])) : '') ?>)' class="w-9 h-9 rounded-xl bg-obsidian border border-white/10 hover:border-yellowgreen/50 text-zinc-300 hover:text-yellowgreen-neon flex items-center justify-center transition-colors" title="Edit">
                                <i class="ph-bold ph-pencil-simple"></i>
                            </button>

                            <button type="button" onclick="deleteLink(<?= (int)$link['id'] ?>)" class="w-9 h-9 rounded-xl bg-obsidian border border-white/10 hover:border-red-500/50 text-zinc-400 hover:text-red-400 flex items-center justify-center transition-colors" title="Delete">
                                <i class="ph-bold ph-trash"></i>
                            </button>
                        </div>
                    </div>
                </div>
            <?php endforeach; ?>
        </div>

        <?php if ($totalPages > 1): ?>
            <div class="flex items-center justify-center gap-2 mt-8">
                <?php for ($p = 1; $p <= $totalPages; $p++): ?>
                    <a href="<?= e(BASE_URL) ?>/dashboard.php?page=<?= $p ?>&status=<?= e($statusFilter) ?>&q=<?= e(urlencode($search)) ?>" class="w-9 h-9 rounded-xl flex items-center justify-center text-sm font-medium transition-colors <?= $p === $page ? 'bg-yellowgreen text-obsidian font-bold' : 'bg-surface border border-white/10 text-zinc-400 hover:text-white' ?>">
                        <?= $p ?>
                    </a>
                <?php endfor; ?>
            </div>
        <?php endif; ?>
    <?php endif; ?>
</section>

<div id="editModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md">
    <div class="w-full max-w-md bg-surface border border-yellowgreen/25 rounded-3xl p-6 card-glow relative">
        <button type="button" onclick="closeEditModal()" class="absolute top-5 right-5 w-9 h-9 rounded-xl bg-white/[0.05] hover:bg-white/10 flex items-center justify-center text-zinc-400 hover:text-white">
            <i class="ph-bold ph-x"></i>
        </button>
        <h3 class="font-wide font-bold text-lg text-white mb-5">Edit Link</h3>
        <form id="editLinkForm" class="space-y-4">
            <input type="hidden" id="editLinkId">
            <div>
                <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Title</label>
                <input type="text" id="editLinkTitle" maxlength="180" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
            </div>
            <div>
                <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Destination URL</label>
                <input type="text" id="editLinkUrl" required class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
            </div>
            <div>
                <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Expiration (Optional)</label>
                <input type="datetime-local" id="editLinkExpiry" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-zinc-200 focus:outline-none focus:border-yellowgreen">
            </div>
            <div class="flex justify-end gap-2 pt-2">
                <button type="button" onclick="closeEditModal()" class="px-4 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-zinc-300">Cancel</button>
                <button type="submit" class="btn-yg px-5 py-2.5 rounded-xl font-wide font-bold text-sm">Save Changes</button>
            </div>
        </form>
    </div>
</div>

<script>
    const csrfToken = <?= json_encode(csrf_token()) ?>;
    const apiEndpoint = <?= json_encode(BASE_URL . '/api.php') ?>;

    async function toggleLinkStatus(id) {
        try {
            const res = await fetch(apiEndpoint, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ action: 'toggle', id: id, csrf_token: csrfToken })
            });
            const data = await res.json();
            if (!data.ok) {
                showToast(data.error || 'Failed to update status', 'error');
                return;
            }
            const badge = document.getElementById(`status-badge-${id}`);
            const icon = document.getElementById(`toggle-icon-${id}`);
            if (data.is_active) {
                badge.className = 'inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-yellowgreen/15 text-yellowgreen-neon border border-yellowgreen/30';
                badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-yellowgreen-neon"></span> Active';
                icon.className = 'ph-bold ph-pause';
                showToast('Link activated');
            } else {
                badge.className = 'inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-zinc-800 text-zinc-400 border border-white/10';
                badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-zinc-500"></span> Paused';
                icon.className = 'ph-bold ph-play';
                showToast('Link paused');
            }
        } catch (err) {
            showToast('Network error', 'error');
        }
    }

    async function deleteLink(id) {
        if (!confirm('Permanently delete this short link and all its analytics?')) return;
        try {
            const res = await fetch(apiEndpoint, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ action: 'delete', id: id, csrf_token: csrfToken })
            });
            const data = await res.json();
            if (!data.ok) {
                showToast(data.error || 'Delete failed', 'error');
                return;
            }
            document.getElementById(`link-row-${id}`)?.remove();
            showToast('Short link deleted');
        } catch (err) {
            showToast('Network error', 'error');
        }
    }

    function openEditModal(id, title, url, expiry) {
        document.getElementById('editLinkId').value = id;
        document.getElementById('editLinkTitle').value = title;
        document.getElementById('editLinkUrl').value = url;
        document.getElementById('editLinkExpiry').value = expiry;
        document.getElementById('editModal').classList.remove('hidden');
    }

    function closeEditModal() {
        document.getElementById('editModal').classList.add('hidden');
    }

    document.getElementById('editLinkForm')?.addEventListener('submit', async (e) => {
        e.preventDefault();
        const id = document.getElementById('editLinkId').value;
        const title = document.getElementById('editLinkTitle').value;
        const original_url = document.getElementById('editLinkUrl').value;
        const expires_at = document.getElementById('editLinkExpiry').value;

        try {
            const res = await fetch(apiEndpoint, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ action: 'edit', id, title, original_url, expires_at, csrf_token: csrfToken })
            });
            const data = await res.json();
            if (!data.ok) {
                showToast(data.error || 'Update failed', 'error');
                return;
            }
            document.getElementById(`link-title-${id}`).textContent = data.title;
            document.getElementById(`link-url-${id}`).textContent = data.original_url;
            closeEditModal();
            showToast('Link updated');
        } catch (err) {
            showToast('Network error', 'error');
        }
    });

    document.getElementById('editModal')?.addEventListener('click', (e) => {
        if (e.target.id === 'editModal') closeEditModal();
    });
</script>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 14. `analytics.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

require_auth();
$pdo = get_db();
$user = current_user();
$userId = (int)$user['id'];
$selectedId = isset($_GET['id']) ? (int)$_GET['id'] : 0;

$userLinksStmt = $pdo->prepare('SELECT id, short_code, title, original_url, clicks FROM short_urls WHERE user_id = ? ORDER BY created_at DESC');
$userLinksStmt->execute([$userId]);
$userLinks = $userLinksStmt->fetchAll();

$selectedLink = null;
if ($selectedId > 0) {
    foreach ($userLinks as $ul) {
        if ((int)$ul['id'] === $selectedId) {
            $selectedLink = $ul;
            break;
        }
    }
    if (!$selectedLink) {
        set_flash('error', 'Link not found.');
        header('Location: ' . BASE_URL . '/analytics.php');
        exit;
    }
}

$filterClause = $selectedLink ? 'su.id = ?' : 'su.user_id = ?';
$filterParam = $selectedLink ? (int)$selectedLink['id'] : $userId;

$dailyStmt = $pdo->prepare("
    SELECT DATE(uc.clicked_at) AS day, COUNT(*) AS hits
    FROM url_clicks uc
    INNER JOIN short_urls su ON uc.short_url_id = su.id
    WHERE $filterClause AND uc.clicked_at >= DATE_SUB(CURDATE(), INTERVAL 6 DAY)
    GROUP BY DATE(uc.clicked_at)
    ORDER BY day ASC
");
$dailyStmt->execute([$filterParam]);
$rawDaily = $dailyStmt->fetchAll(PDO::FETCH_KEY_PAIR);

$chartDays = [];
$maxHits = 1;
for ($i = 6; $i >= 0; $i--) {
    $dateKey = date('Y-m-d', strtotime("-$i days"));
    $label = date('D', strtotime($dateKey));
    $hits = (int)($rawDaily[$dateKey] ?? 0);
    if ($hits > $maxHits) {
        $maxHits = $hits;
    }
    $chartDays[] = ['date' => $dateKey, 'label' => $label, 'hits' => $hits];
}

$deviceStmt = $pdo->prepare("
    SELECT uc.device_type, COUNT(*) AS hits
    FROM url_clicks uc
    INNER JOIN short_urls su ON uc.short_url_id = su.id
    WHERE $filterClause
    GROUP BY uc.device_type
    ORDER BY hits DESC
");
$deviceStmt->execute([$filterParam]);
$devices = $deviceStmt->fetchAll();

$browserStmt = $pdo->prepare("
    SELECT uc.browser, COUNT(*) AS hits
    FROM url_clicks uc
    INNER JOIN short_urls su ON uc.short_url_id = su.id
    WHERE $filterClause
    GROUP BY uc.browser
    ORDER BY hits DESC
");
$browserStmt->execute([$filterParam]);
$browsers = $browserStmt->fetchAll();

$logsStmt = $pdo->prepare("
    SELECT uc.device_type, uc.browser, uc.referer, uc.ip_address, uc.clicked_at, su.short_code
    FROM url_clicks uc
    INNER JOIN short_urls su ON uc.short_url_id = su.id
    WHERE $filterClause
    ORDER BY uc.clicked_at DESC
    LIMIT 15
");
$logsStmt->execute([$filterParam]);
$recentLogs = $logsStmt->fetchAll();

$totalWindowClicks = array_sum(array_column($chartDays, 'hits'));
$totalDevicesClicks = max(1, array_sum(array_column($devices, 'hits')));

$pageTitle = 'Analytics — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
        <div>
            <div class="flex items-center gap-2 text-xs font-wide font-bold uppercase tracking-widest text-yellowgreen-neon mb-1">
                <i class="ph-bold ph-pulse"></i>
                <span>Click Telemetry</span>
            </div>
            <h1 class="font-wide font-extrabold text-2xl sm:text-3xl text-white">
                <?= $selectedLink ? '/' . e($selectedLink['short_code']) : 'Workspace Analytics' ?>
            </h1>
            <?php if ($selectedLink): ?>
                <p class="text-xs text-zinc-500 mt-1 truncate max-w-xl"><?= e($selectedLink['original_url']) ?></p>
            <?php endif; ?>
        </div>

        <form method="GET" action="<?= e(BASE_URL) ?>/analytics.php" class="flex items-center gap-2">
            <select name="id" onchange="this.form.submit()" class="px-4 py-2.5 rounded-xl bg-surface border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                <option value="0" <?= $selectedId === 0 ? 'selected' : '' ?>>All Short Links</option>
                <?php foreach ($userLinks as $ul): ?>
                    <option value="<?= (int)$ul['id'] ?>" <?= $selectedId === (int)$ul['id'] ? 'selected' : '' ?>>
                        /<?= e($ul['short_code']) ?> (<?= (int)$ul['clicks'] ?>)
                    </option>
                <?php endforeach; ?>
            </select>
        </form>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-8">
        <div class="lg:col-span-2 bg-surface/90 border border-white/[0.07] rounded-3xl p-6">
            <div class="flex items-center justify-between mb-6">
                <div>
                    <h2 class="font-wide font-bold text-lg text-white">7-Day Click Velocity</h2>
                    <p class="text-xs text-zinc-500">Total clicks in the last 7 days: <span class="text-yellowgreen-neon font-semibold"><?= number_format($totalWindowClicks) ?></span></p>
                </div>
                <span class="px-3 py-1 rounded-full bg-yellowgreen/10 border border-yellowgreen/30 text-yellowgreen-neon text-xs font-semibold">Live</span>
            </div>

            <div class="grid grid-cols-7 gap-3 items-end h-52 pt-4">
                <?php foreach ($chartDays as $day): ?>
                    <?php $heightPct = max(6, (int)round(($day['hits'] / $maxHits) * 100)); ?>
                    <div class="flex flex-col items-center gap-2 h-full justify-end group">
                        <span class="text-[11px] font-wide font-bold text-zinc-400 group-hover:text-yellowgreen-neon transition-colors"><?= $day['hits'] ?></span>
                        <div class="w-full max-w-[44px] bg-obsidian rounded-xl p-1 h-36 flex items-end border border-white/[0.05]">
                            <div style="height: <?= $heightPct ?>%;" class="w-full rounded-lg bg-gradient-to-t from-yellowgreen-moss via-yellowgreen to-yellowgreen-neon transition-all duration-500 group-hover:shadow-[0_0_20px_rgba(180,240,60,0.45)]"></div>
                        </div>
                        <span class="text-xs text-zinc-500 font-medium"><?= e($day['label']) ?></span>
                    </div>
                <?php endforeach; ?>
            </div>
        </div>

        <div class="space-y-6">
            <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6">
                <h2 class="font-wide font-bold text-base text-white mb-4 flex items-center gap-2">
                    <i class="ph-duotone ph-devices text-yellowgreen-neon text-lg"></i>
                    <span>Devices</span>
                </h2>
                <?php if (empty($devices)): ?>
                    <p class="text-xs text-zinc-500">No device telemetry recorded yet.</p>
                <?php else: ?>
                    <div class="space-y-3">
                        <?php foreach ($devices as $dev): ?>
                            <?php $pct = (int)round(($dev['hits'] / $totalDevicesClicks) * 100); ?>
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-zinc-300 font-medium"><?= e($dev['device_type']) ?></span>
                                    <span class="text-yellowgreen-neon font-semibold"><?= $pct ?>% (<?= (int)$dev['hits'] ?>)</span>
                                </div>
                                <div class="w-full h-2 rounded-full bg-obsidian overflow-hidden">
                                    <div style="width: <?= $pct ?>%;" class="h-full bg-yellowgreen rounded-full"></div>
                                </div>
                            </div>
                        <?php endforeach; ?>
                    </div>
                <?php endif; ?>
            </div>

            <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6">
                <h2 class="font-wide font-bold text-base text-white mb-4 flex items-center gap-2">
                    <i class="ph-duotone ph-browsers text-yellowgreen-neon text-lg"></i>
                    <span>Browsers</span>
                </h2>
                <?php if (empty($browsers)): ?>
                    <p class="text-xs text-zinc-500">No browser telemetry recorded yet.</p>
                <?php else: ?>
                    <div class="flex flex-wrap gap-2">
                        <?php foreach ($browsers as $br): ?>
                            <span class="px-3 py-1.5 rounded-xl bg-obsidian border border-white/10 text-xs text-zinc-200 inline-flex items-center gap-2">
                                <span><?= e($br['browser']) ?></span>
                                <span class="text-yellowgreen-neon font-bold"><?= (int)$br['hits'] ?></span>
                            </span>
                        <?php endforeach; ?>
                    </div>
                <?php endif; ?>
            </div>
        </div>
    </div>

    <div class="bg-surface/90 border border-white/[0.07] rounded-3xl p-6">
        <h2 class="font-wide font-bold text-lg text-white mb-4">Recent Click Events</h2>
        <?php if (empty($recentLogs)): ?>
            <p class="text-sm text-zinc-500">Clicks will appear here in real time when visitors follow your short links.</p>
        <?php else: ?>
            <div class="overflow-x-auto">
                <table class="w-full text-left text-sm">
                    <thead>
                        <tr class="border-b border-white/[0.07] text-xs uppercase tracking-wider text-zinc-500">
                            <th class="pb-3 pr-4">Slug</th>
                            <th class="pb-3 pr-4">Device</th>
                            <th class="pb-3 pr-4">Browser</th>
                            <th class="pb-3 pr-4">Referrer</th>
                            <th class="pb-3 pr-4">IP</th>
                            <th class="pb-3">Timestamp</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-white/[0.05]">
                        <?php foreach ($recentLogs as $log): ?>
                            <tr class="hover:bg-white/[0.02]">
                                <td class="py-3 pr-4 font-wide font-semibold text-yellowgreen-neon">/<?= e($log['short_code']) ?></td>
                                <td class="py-3 pr-4 text-zinc-300"><?= e($log['device_type']) ?></td>
                                <td class="py-3 pr-4 text-zinc-300"><?= e($log['browser']) ?></td>
                                <td class="py-3 pr-4 text-zinc-400 max-w-[200px] truncate"><?= e($log['referer'] ?: 'Direct') ?></td>
                                <td class="py-3 pr-4 text-zinc-500 font-mono text-xs"><?= e($log['ip_address'] ?: '—') ?></td>
                                <td class="py-3 text-zinc-400 text-xs"><?= e(date('M j, Y H:i', strtotime($log['clicked_at']))) ?></td>
                            </tr>
                        <?php endforeach; ?>
                    </tbody>
                </table>
            </div>
        <?php endif; ?>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 15. `profile.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

require_auth();
$pdo = get_db();
$user = current_user();
$userId = (int)$user['id'];

if (isset($_GET['export']) && $_GET['export'] === 'csv') {
    $stmt = $pdo->prepare('SELECT short_code, original_url, title, clicks, is_active, expires_at, created_at FROM short_urls WHERE user_id = ? ORDER BY created_at DESC');
    $stmt->execute([$userId]);
    $rows = $stmt->fetchAll();

    header('Content-Type: text/csv; charset=utf-8');
    header('Content-Disposition: attachment; filename="axon-links-' . date('Ymd') . '.csv"');
    $out = fopen('php://output', 'w');
    fputcsv($out, ['Short URL', 'Destination URL', 'Title', 'Clicks', 'Active', 'Expires At', 'Created At']);
    foreach ($rows as $row) {
        fputcsv($out, [
            short_link_url($row['short_code']),
            $row['original_url'],
            $row['title'],
            $row['clicks'],
            $row['is_active'] ? 'Yes' : 'No',
            $row['expires_at'] ?: '',
            $row['created_at']
        ]);
    }
    fclose($out);
    exit;
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!verify_csrf($_POST['csrf_token'] ?? null)) {
        set_flash('error', 'Security verification failed.');
    } else {
        $action = $_POST['action'] ?? '';
        if ($action === 'update_profile') {
            $name = trim($_POST['name'] ?? '');
            $email = strtolower(trim($_POST['email'] ?? ''));

            if (mb_strlen($name) < 2 || !filter_var($email, FILTER_VALIDATE_EMAIL)) {
                set_flash('error', 'Please enter a valid name and email address.');
            } else {
                $chk = $pdo->prepare('SELECT id FROM users WHERE email = ? AND id != ? LIMIT 1');
                $chk->execute([$email, $userId]);
                if ($chk->fetch()) {
                    set_flash('error', 'Email address is already in use by another account.');
                } else {
                    $upd = $pdo->prepare('UPDATE users SET name = ?, email = ? WHERE id = ?');
                    $upd->execute([$name, $email, $userId]);
                    set_flash('success', 'Profile updated.');
                }
            }
        } elseif ($action === 'change_password') {
            $current = $_POST['current_password'] ?? '';
            $newPass = $_POST['new_password'] ?? '';
            $confirm = $_POST['confirm_password'] ?? '';

            $stmt = $pdo->prepare('SELECT password_hash FROM users WHERE id = ? LIMIT 1');
            $stmt->execute([$userId]);
            $hash = (string)$stmt->fetchColumn();

            if (!password_verify($current, $hash)) {
                set_flash('error', 'Current password is incorrect.');
            } elseif (strlen($newPass) < 8) {
                set_flash('error', 'New password must be at least 8 characters.');
            } elseif ($newPass !== $confirm) {
                set_flash('error', 'New passwords do not match.');
            } else {
                $newHash = password_hash($newPass, PASSWORD_BCRYPT);
                $upd = $pdo->prepare('UPDATE users SET password_hash = ? WHERE id = ?');
                $upd->execute([$newHash, $userId]);
                set_flash('success', 'Password changed successfully.');
            }
        }
    }
    header('Location: ' . BASE_URL . '/profile.php');
    exit;
}

$pageTitle = 'Account Settings — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
        <div>
            <h1 class="font-wide font-extrabold text-2xl sm:text-3xl text-white">Account Settings</h1>
            <p class="text-sm text-zinc-400 mt-1">Manage your profile, security credentials, and link data.</p>
        </div>
        <a href="<?= e(BASE_URL) ?>/profile.php?export=csv" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-surface border border-yellowgreen/30 text-yellowgreen-neon hover:bg-yellowgreen/10 text-sm font-semibold transition-colors self-start">
            <i class="ph-bold ph-export"></i>
            <span>Export Links (CSV)</span>
        </a>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="bg-surface/95 border border-white/[0.07] rounded-3xl p-6">
            <h2 class="font-wide font-bold text-lg text-white mb-5 flex items-center gap-2">
                <i class="ph-duotone ph-user-circle text-yellowgreen-neon text-xl"></i>
                <span>Profile Information</span>
            </h2>
            <form method="POST" action="<?= e(BASE_URL) ?>/profile.php" class="space-y-4">
                <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">
                <input type="hidden" name="action" value="update_profile">
                <div>
                    <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Name</label>
                    <input type="text" name="name" required value="<?= e($user['name']) ?>" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                </div>
                <div>
                    <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Email</label>
                    <input type="email" name="email" required value="<?= e($user['email']) ?>" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                </div>
                <button type="submit" class="btn-yg px-5 py-3 rounded-xl font-wide font-bold text-sm">Save Profile</button>
            </form>
        </div>

        <div class="bg-surface/95 border border-white/[0.07] rounded-3xl p-6">
            <h2 class="font-wide font-bold text-lg text-white mb-5 flex items-center gap-2">
                <i class="ph-duotone ph-lock-key text-yellowgreen-neon text-xl"></i>
                <span>Security Password</span>
            </h2>
            <form method="POST" action="<?= e(BASE_URL) ?>/profile.php" class="space-y-4">
                <input type="hidden" name="csrf_token" value="<?= e(csrf_token()) ?>">
                <input type="hidden" name="action" value="change_password">
                <div>
                    <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Current Password</label>
                    <input type="password" name="current_password" required class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                </div>
                <div>
                    <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">New Password</label>
                    <input type="password" name="new_password" required minlength="8" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                </div>
                <div>
                    <label class="block text-xs font-wide font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Confirm New Password</label>
                    <input type="password" name="confirm_password" required minlength="8" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-yellowgreen">
                </div>
                <button type="submit" class="px-5 py-3 rounded-xl bg-surfaceLight border border-yellowgreen/35 text-yellowgreen-neon hover:bg-yellowgreen hover:text-obsidian font-wide font-bold text-sm transition-colors">Update Password</button>
            </form>
        </div>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### 16. `redirect.php`

```php
<?php
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';

$code = trim($_GET['c'] ?? '');
$statusTitle = 'Link Not Found';
$statusMessage = 'The short link you requested does not exist or may have been removed.';
$statusCode = 404;

if ($code !== '') {
    $pdo = get_db();
    $stmt = $pdo->prepare('SELECT id, original_url, is_active, expires_at FROM short_urls WHERE short_code = ? LIMIT 1');
    $stmt->execute([$code]);
    $link = $stmt->fetch();

    if ($link) {
        if ((int)$link['is_active'] === 0) {
            $statusTitle = 'Link Paused';
            $statusMessage = 'This short link has been temporarily paused by its owner.';
            $statusCode = 410;
        } elseif (!empty($link['expires_at']) && strtotime($link['expires_at']) < time()) {
            $statusTitle = 'Link Expired';
            $statusMessage = 'This short link has reached its scheduled expiration date.';
            $statusCode = 410;
        } else {
            $pdo->prepare('UPDATE short_urls SET clicks = clicks + 1 WHERE id = ?')->execute([(int)$link['id']]);

            $ua = substr($_SERVER['HTTP_USER_AGENT'] ?? '', 0, 512);
            $referer = substr($_SERVER['HTTP_REFERER'] ?? '', 0, 512);
            $ip = substr($_SERVER['HTTP_X_FORWARDED_FOR'] ?? $_SERVER['REMOTE_ADDR'] ?? '', 0, 45);
            if (strpos($ip, ',') !== false) {
                $ip = trim(explode(',', $ip)[0]);
            }
            $parsed = parse_user_agent($ua);

            $logStmt = $pdo->prepare('INSERT INTO url_clicks (short_url_id, ip_address, user_agent, referer, device_type, browser) VALUES (?, ?, ?, ?, ?, ?)');
            $logStmt->execute([(int)$link['id'], $ip, $ua, $referer ?: null, $parsed['device'], $parsed['browser']]);

            header('Location: ' . $link['original_url'], true, 302);
            exit;
        }
    }
}

http_response_code($statusCode);
$pageTitle = $statusTitle . ' — AXON';
require_once __DIR__ . '/includes/header.php';
?>

<section class="max-w-lg mx-auto px-4 py-20 text-center">
    <div class="bg-surface/95 border border-yellowgreen/20 rounded-3xl p-8 sm:p-10 card-glow">
        <div class="w-16 h-16 rounded-2xl bg-yellowgreen/10 border border-yellowgreen/30 text-yellowgreen-neon flex items-center justify-center mx-auto mb-5">
            <i class="ph-duotone ph-link-break text-3xl"></i>
        </div>
        <div class="font-wide font-extrabold text-5xl text-yellowgreen-neon mb-2"><?= $statusCode ?></div>
        <h1 class="font-wide font-bold text-2xl text-white mb-3"><?= e($statusTitle) ?></h1>
        <p class="text-sm text-zinc-400 leading-relaxed mb-7"><?= e($statusMessage) ?></p>
        <a href="<?= e(BASE_URL) ?>/index.php" class="btn-yg inline-flex items-center gap-2 px-6 py-3 rounded-xl font-wide font-bold text-sm">
            <i class="ph-bold ph-house"></i>
            <span>Return to AXON</span>
        </a>
    </div>
</section>

<?php require_once __DIR__ . '/includes/footer.php'; ?>
```

---

### Quick Setup Instructions

1. Import `database.sql` into your MySQL server.
2. Update `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASS` inside `config/database.php`.
3. Run via **Apache** (`mod_rewrite` enabled for `.htaccess`) or start locally using PHP's built-in server with the included router:
   ```bash
   php -S localhost:8000 router.php
   ```
