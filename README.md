
# Flinch Creator Platform Backend Architecture

---

## You

A static site built with HTML, Vanilla JS, Tailwind CSS and some js libraries that aid in some functions, Flinch, a social platform for creators, where designers, creators, designers, actors, artists showcase their projects, post updates, and more. But not a all-categories' platform, but targeting creators. Built on Turso Database, and running on a host that supports PHP. The design features light and dark theme, X(Twitter) inspired layout, Phosphor icons, DM Sans font, and a minimalist dashboard for managing personal portfolios and community engagements. All the features that a professional social media platform possesses, the verified accounts with verification badges, different oauth options, GitHub, X, Tiktok, Google, and Facebook login integration plus real-time notifications for interactions and activity. I want you to generate all php backend controllers and database structure, along with the necessary API endpoints to ensure seamless cross-platform communication. And secure user authentication with JWT tokens to maintain persistent and protected sessions. All codes clean, bugless and free from code comments. Everything compatible with infinityfree so that it can be tested there before production.  No react or other non php or static .

---

## AI Studio

Below is the complete, self-contained **Flinch** creator platform architecture—database schema, zero-dependency PHP 8.x backend controllers, JWT authentication, 5-provider OAuth2 integration, real-time notifications, API router, and the static HTML/Tailwind/Vanilla JS frontend—engineered specifically for **Turso (libSQL HTTP v2 Pipeline)** and **InfinityFree** shared hosting compatibility.

### Key InfinityFree & Turso Compatibility Measures
- **Zero Composer / CLI Dependency:** Pure PHP 8.x using native `curl`, `openssl`, `hash_hmac`, `fileinfo`, and `json`.
- **Turso HTTP v2 Pipeline:** Communicates over HTTPS port `443` (`https://<db>-<org>.turso.io/v2/pipeline`), which is permitted by InfinityFree's outbound firewall.
- **Authorization Header Preservation:** `api/.htaccess` explicitly forwards `HTTP_AUTHORIZATION` to PHP so JWT Bearer tokens are not stripped by Apache CGI/FastCGI.
- **InfinityFree Timeout-Safe Real-Time Notifications:** `NotificationController::stream()` uses Server-Sent Events (SSE) with a bounded 20-second loop and `retry: 3000` auto-reconnect, preventing PHP worker lockups or InfinityFree execution timeouts, paired with a fast delta-polling fallback.

---

### 1. Database Structure (`api/database/schema.sql`)

Run this schema once against your Turso database via the Turso CLI (`turso db shell <db-name> < schema.sql`) or Turso Dashboard SQL console.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS users (
    id TEXT PRIMARY KEY,
    username TEXT NOT NULL UNIQUE,
    email TEXT UNIQUE,
    password_hash TEXT DEFAULT NULL,
    display_name TEXT NOT NULL,
    bio TEXT NOT NULL DEFAULT '',
    creator_role TEXT NOT NULL DEFAULT 'Creator',
    avatar_url TEXT NOT NULL DEFAULT '',
    banner_url TEXT NOT NULL DEFAULT '',
    website_url TEXT NOT NULL DEFAULT '',
    location TEXT NOT NULL DEFAULT '',
    is_verified INTEGER NOT NULL DEFAULT 0,
    verification_tier TEXT NOT NULL DEFAULT 'none',
    role TEXT NOT NULL DEFAULT 'user',
    followers_count INTEGER NOT NULL DEFAULT 0,
    following_count INTEGER NOT NULL DEFAULT 0,
    posts_count INTEGER NOT NULL DEFAULT 0,
    projects_count INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS oauth_accounts (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    provider TEXT NOT NULL,
    provider_user_id TEXT NOT NULL,
    provider_username TEXT NOT NULL DEFAULT '',
    access_token TEXT NOT NULL DEFAULT '',
    created_at TEXT NOT NULL,
    UNIQUE(provider, provider_user_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS oauth_states (
    state TEXT PRIMARY KEY,
    provider TEXT NOT NULL,
    code_verifier TEXT NOT NULL DEFAULT '',
    user_id TEXT DEFAULT NULL,
    redirect_uri TEXT NOT NULL DEFAULT '',
    expires_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS refresh_tokens (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    token_hash TEXT NOT NULL UNIQUE,
    expires_at TEXT NOT NULL,
    revoked INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS projects (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    title TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    summary TEXT NOT NULL DEFAULT '',
    description TEXT NOT NULL DEFAULT '',
    discipline TEXT NOT NULL DEFAULT 'Design',
    cover_url TEXT NOT NULL DEFAULT '',
    media_urls TEXT NOT NULL DEFAULT '[]',
    tags TEXT NOT NULL DEFAULT '[]',
    external_url TEXT NOT NULL DEFAULT '',
    status TEXT NOT NULL DEFAULT 'published',
    featured INTEGER NOT NULL DEFAULT 0,
    views_count INTEGER NOT NULL DEFAULT 0,
    likes_count INTEGER NOT NULL DEFAULT 0,
    bookmarks_count INTEGER NOT NULL DEFAULT 0,
    comments_count INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS posts (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    project_id TEXT DEFAULT NULL,
    parent_id TEXT DEFAULT NULL,
    repost_of_id TEXT DEFAULT NULL,
    content TEXT NOT NULL DEFAULT '',
    media_urls TEXT NOT NULL DEFAULT '[]',
    category TEXT NOT NULL DEFAULT 'Update',
    likes_count INTEGER NOT NULL DEFAULT 0,
    reposts_count INTEGER NOT NULL DEFAULT 0,
    replies_count INTEGER NOT NULL DEFAULT 0,
    bookmarks_count INTEGER NOT NULL DEFAULT 0,
    views_count INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE SET NULL,
    FOREIGN KEY (parent_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (repost_of_id) REFERENCES posts(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS likes (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    target_type TEXT NOT NULL,
    target_id TEXT NOT NULL,
    created_at TEXT NOT NULL,
    UNIQUE(user_id, target_type, target_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS bookmarks (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    target_type TEXT NOT NULL,
    target_id TEXT NOT NULL,
    created_at TEXT NOT NULL,
    UNIQUE(user_id, target_type, target_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS project_comments (
    id TEXT PRIMARY KEY,
    project_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at TEXT NOT NULL,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS follows (
    follower_id TEXT NOT NULL,
    following_id TEXT NOT NULL,
    created_at TEXT NOT NULL,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (following_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS notifications (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    actor_id TEXT DEFAULT NULL,
    type TEXT NOT NULL,
    entity_type TEXT NOT NULL DEFAULT '',
    entity_id TEXT NOT NULL DEFAULT '',
    message TEXT NOT NULL,
    is_read INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (actor_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS verification_requests (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    tier TEXT NOT NULL DEFAULT 'creator',
    portfolio_url TEXT NOT NULL,
    discipline TEXT NOT NULL,
    notes TEXT NOT NULL DEFAULT '',
    status TEXT NOT NULL DEFAULT 'pending',
    reviewed_by TEXT DEFAULT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_users_username ON users(username);
CREATE INDEX IF NOT EXISTS idx_users_role ON users(creator_role);
CREATE INDEX IF NOT EXISTS idx_projects_user ON projects(user_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_projects_discipline ON projects(discipline, status, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_posts_user ON posts(user_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_posts_parent ON posts(parent_id, created_at ASC);
CREATE INDEX IF NOT EXISTS idx_posts_repost ON posts(repost_of_id);
CREATE INDEX IF NOT EXISTS idx_posts_created ON posts(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_likes_target ON likes(target_type, target_id);
CREATE INDEX IF NOT EXISTS idx_bookmarks_user ON bookmarks(user_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_notifications_user ON notifications(user_id, is_read, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_follows_following ON follows(following_id);
```

---

### 2. Server Routing & Configuration

#### `htdocs/.htaccess`
```apache
RewriteEngine On
RewriteCond %{REQUEST_URI} ^/api/ [NC]
RewriteRule ^ - [L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^ index.html [L]
```

#### `htdocs/api/.htaccess`
```apache
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteRule ^(config|core|controllers|database)/ - [F,L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

#### `htdocs/uploads/.htaccess`
```apache
<FilesMatch "\.(?i:php|phtml|php3|php4|php5|php7|php8|phar|pl|py|cgi|sh)$">
    Require all denied
</FilesMatch>
```

#### `htdocs/api/config/config.php`
```php
<?php
declare(strict_types=1);

return [
    'app_url' => 'https://your-site.infinityfreeapp.com',
    'cors_origin' => '*',
    'turso' => [
        'url' => 'https://your-db-your-org.turso.io',
        'auth_token' => 'YOUR_TURSO_DATABASE_AUTH_TOKEN',
    ],
    'jwt' => [
        'secret' => 'REPLACE_WITH_64_CHAR_RANDOM_HEX_SECRET_KEY',
        'issuer' => 'flinch.creators',
        'access_ttl' => 3600,
        'refresh_ttl' => 2592000,
    ],
    'uploads' => [
        'dir' => dirname(__DIR__, 2) . '/uploads',
        'base_url' => '/uploads',
        'max_bytes' => 5242880,
    ],
    'oauth' => [
        'github' => [
            'client_id' => 'YOUR_GITHUB_CLIENT_ID',
            'client_secret' => 'YOUR_GITHUB_CLIENT_SECRET',
        ],
        'x' => [
            'client_id' => 'YOUR_X_CLIENT_ID',
            'client_secret' => 'YOUR_X_CLIENT_SECRET',
        ],
        'tiktok' => [
            'client_id' => 'YOUR_TIKTOK_CLIENT_KEY',
            'client_secret' => 'YOUR_TIKTOK_CLIENT_SECRET',
        ],
        'google' => [
            'client_id' => 'YOUR_GOOGLE_CLIENT_ID',
            'client_secret' => 'YOUR_GOOGLE_CLIENT_SECRET',
        ],
        'facebook' => [
            'client_id' => 'YOUR_FACEBOOK_APP_ID',
            'client_secret' => 'YOUR_FACEBOOK_APP_SECRET',
        ],
    ],
];
```

---

### 3. Core Backend Engine (`htdocs/api/core/`)

#### `htdocs/api/core/TursoClient.php`
```php
<?php
declare(strict_types=1);

class TursoClient
{
    private string $pipelineUrl;
    private string $authToken;

    public function __construct(string $baseUrl, string $authToken)
    {
        $normalized = preg_replace('#^(libsql|turso)://#', 'https://', rtrim($baseUrl, '/'));
        $this->pipelineUrl = $normalized . '/v2/pipeline';
        $this->authToken = $authToken;
    }

    public function query(string $sql, array $params = []): array
    {
        $res = $this->runPipeline([
            ['sql' => $sql, 'params' => $params],
        ]);
        return $res[0]['rows'];
    }

    public function queryOne(string $sql, array $params = []): ?array
    {
        $rows = $this->query($sql, $params);
        return $rows[0] ?? null;
    }

    public function execute(string $sql, array $params = []): array
    {
        $res = $this->runPipeline([
            ['sql' => 'PRAGMA foreign_keys = ON', 'params' => []],
            ['sql' => $sql, 'params' => $params],
        ]);
        return [
            'affected_rows' => $res[1]['affected_row_count'],
            'last_insert_rowid' => $res[1]['last_insert_rowid'],
        ];
    }

    public function batch(array $statements): array
    {
        $pipeline = [
            ['sql' => 'PRAGMA foreign_keys = ON', 'params' => []],
            ['sql' => 'BEGIN IMMEDIATE', 'params' => []],
        ];
        foreach ($statements as $stmt) {
            $pipeline[] = [
                'sql' => $stmt['sql'],
                'params' => $stmt['params'] ?? [],
            ];
        }
        $pipeline[] = ['sql' => 'COMMIT', 'params' => []];
        $res = $this->runPipeline($pipeline);
        return array_slice($res, 2, count($statements));
    }

    public static function uuid(): string
    {
        $data = random_bytes(16);
        $data[6] = chr((ord($data[6]) & 0x0f) | 0x40);
        $data[8] = chr((ord($data[8]) & 0x3f) | 0x80);
        return vsprintf('%s%s-%s-%s-%s-%s%s%s', str_split(bin2hex($data), 4));
    }

    public static function now(): string
    {
        return gmdate('Y-m-d\TH:i:s\Z');
    }

    private function runPipeline(array $statements): array
    {
        $requests = [];
        foreach ($statements as $stmt) {
            $exec = [
                'type' => 'execute',
                'stmt' => [
                    'sql' => $stmt['sql'],
                ],
            ];
            if (!empty($stmt['params'])) {
                $exec['stmt']['args'] = array_map([$this, 'encodeArg'], array_values($stmt['params']));
            }
            $requests[] = $exec;
        }
        $requests[] = ['type' => 'close'];

        $payload = json_encode(['requests' => $requests], JSON_UNESCAPED_SLASHES);

        $ch = curl_init($this->pipelineUrl);
        curl_setopt_array($ch, [
            CURLOPT_POST => true,
            CURLOPT_POSTFIELDS => $payload,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => 15,
            CURLOPT_CONNECTTIMEOUT => 5,
            CURLOPT_SSL_VERIFYPEER => true,
            CURLOPT_HTTPHEADER => [
                'Authorization: Bearer ' . $this->authToken,
                'Content-Type: application/json',
                'Accept: application/json',
            ],
        ]);

        $raw = curl_exec($ch);
        $errno = curl_errno($ch);
        $err = curl_error($ch);
        $status = (int)curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);

        if ($errno !== 0 || $raw === false) {
            throw new RuntimeException('Database connection failed: ' . $err, 502);
        }

        if ($status < 200 || $status >= 300) {
            throw new RuntimeException('Database HTTP error ' . $status, 502);
        }

        $decoded = json_decode($raw, true);
        if (!is_array($decoded) || !isset($decoded['results'])) {
            throw new RuntimeException('Malformed database response', 502);
        }

        $parsed = [];
        $count = count($statements);
        for ($i = 0; $i < $count; $i++) {
            $entry = $decoded['results'][$i] ?? null;
            if (!is_array($entry)) {
                throw new RuntimeException('Missing pipeline step result', 502);
            }
            if (($entry['type'] ?? '') === 'error') {
                $msg = $entry['error']['message'] ?? 'SQL execution error';
                throw new RuntimeException($msg, 400);
            }
            $result = $entry['response']['result'] ?? [];
            $cols = $result['cols'] ?? [];
            $rawRows = $result['rows'] ?? [];
            $rows = [];
            foreach ($rawRows as $rawRow) {
                $assoc = [];
                foreach ($cols as $idx => $col) {
                    $colName = (string)($col['name'] ?? ('col_' . $idx));
                    $cell = $rawRow[$idx] ?? ['type' => 'null'];
                    $assoc[$colName] = $this->decodeCell($cell);
                }
                $rows[] = $assoc;
            }
            $parsed[] = [
                'rows' => $rows,
                'affected_row_count' => (int)($result['affected_row_count'] ?? 0),
                'last_insert_rowid' => $result['last_insert_rowid'] ?? null,
            ];
        }

        return $parsed;
    }

    private function encodeArg(mixed $value): array
    {
        if ($value === null) {
            return ['type' => 'null'];
        }
        if (is_bool($value)) {
            return ['type' => 'integer', 'value' => $value ? '1' : '0'];
        }
        if (is_int($value)) {
            return ['type' => 'integer', 'value' => (string)$value];
        }
        if (is_float($value)) {
            return ['type' => 'float', 'value' => $value];
        }
        return ['type' => 'text', 'value' => (string)$value];
    }

    private function decodeCell(array $cell): mixed
    {
        $type = $cell['type'] ?? 'null';
        return match ($type) {
            'null' => null,
            'integer' => (int)($cell['value'] ?? 0),
            'float' => (float)($cell['value'] ?? 0.0),
            'blob' => base64_decode((string)($cell['base64'] ?? '')),
            default => (string)($cell['value'] ?? ''),
        };
    }
}
```

#### `htdocs/api/core/JwtService.php`
```php
<?php
declare(strict_types=1);

class JwtService
{
    private string $secret;
    private string $issuer;
    private int $accessTtl;

    public function __construct(string $secret, string $issuer, int $accessTtl = 3600)
    {
        $this->secret = $secret;
        $this->issuer = $issuer;
        $this->accessTtl = $accessTtl;
    }

    public function createAccessToken(array $user): string
    {
        $now = time();
        $header = ['alg' => 'HS256', 'typ' => 'JWT'];
        $payload = [
            'iss' => $this->issuer,
            'iat' => $now,
            'exp' => $now + $this->accessTtl,
            'sub' => $user['id'],
            'username' => $user['username'],
            'role' => $user['role'] ?? 'user',
            'type' => 'access',
        ];

        $segments = [
            $this->base64UrlEncode(json_encode($header, JSON_UNESCAPED_SLASHES)),
            $this->base64UrlEncode(json_encode($payload, JSON_UNESCAPED_SLASHES)),
        ];
        $signingInput = implode('.', $segments);
        $signature = hash_hmac('sha256', $signingInput, $this->secret, true);
        $segments[] = $this->base64UrlEncode($signature);

        return implode('.', $segments);
    }

    public function verifyAccessToken(string $token): ?array
    {
        $parts = explode('.', $token);
        if (count($parts) !== 3) {
            return null;
        }

        [$encodedHeader, $encodedPayload, $encodedSig] = $parts;
        $header = json_decode($this->base64UrlDecode($encodedHeader), true);
        $payload = json_decode($this->base64UrlDecode($encodedPayload), true);
        $sig = $this->base64UrlDecode($encodedSig);

        if (!is_array($header) || !is_array($payload) || ($header['alg'] ?? '') !== 'HS256') {
            return null;
        }

        $expectedSig = hash_hmac('sha256', $encodedHeader . '.' . $encodedPayload, $this->secret, true);
        if (!hash_equals($expectedSig, $sig)) {
            return null;
        }

        $now = time();
        if (($payload['iss'] ?? '') !== $this->issuer) {
            return null;
        }
        if (($payload['type'] ?? '') !== 'access') {
            return null;
        }
        if (!isset($payload['exp']) || (int)$payload['exp'] < $now) {
            return null;
        }
        if (empty($payload['sub'])) {
            return null;
        }

        return $payload;
    }

    private function base64UrlEncode(string $data): string
    {
        return rtrim(strtr(base64_encode($data), '+/', '-_'), '=');
    }

    private function base64UrlDecode(string $data): string
    {
        $remainder = strlen($data) % 4;
        if ($remainder > 0) {
            $data .= str_repeat('=', 4 - $remainder);
        }
        $decoded = base64_decode(strtr($data, '-_', '+/'), true);
        return $decoded === false ? '' : $decoded;
    }
}
```

#### `htdocs/api/core/Request.php`
```php
<?php
declare(strict_types=1);

class Request
{
    public string $method;
    public string $path;
    public array $query;
    public array $body;
    public array $params = [];
    public ?array $user = null;

    public function __construct()
    {
        $this->method = strtoupper($_SERVER['REQUEST_METHOD'] ?? 'GET');
        $uriPath = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/';
        $scriptDir = rtrim(str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME'] ?? '')), '/');
        if ($scriptDir !== '' && $scriptDir !== '/' && str_starts_with($uriPath, $scriptDir)) {
            $uriPath = substr($uriPath, strlen($scriptDir));
        }
        $this->path = '/' . trim($uriPath, '/');
        if ($this->path !== '/') {
            $this->path = rtrim($this->path, '/');
        }
        $this->query = $_GET;

        $raw = file_get_contents('php://input');
        $decoded = $raw !== false && $raw !== '' ? json_decode($raw, true) : null;
        $this->body = is_array($decoded) ? $decoded : $_POST;
    }

    public function input(string $key, mixed $default = null): mixed
    {
        return $this->body[$key] ?? $default;
    }

    public function queryParam(string $key, mixed $default = null): mixed
    {
        return $this->query[$key] ?? $default;
    }

    public function bearerToken(): ?string
    {
        $headers = [
            $_SERVER['HTTP_AUTHORIZATION'] ?? '',
            $_SERVER['REDIRECT_HTTP_AUTHORIZATION'] ?? '',
            $_SERVER['HTTP_X_AUTH_TOKEN'] ?? '',
        ];
        if (function_exists('getallheaders')) {
            $all = getallheaders();
            if (is_array($all)) {
                foreach ($all as $k => $v) {
                    $lk = strtolower((string)$k);
                    if ($lk === 'authorization' || $lk === 'x-auth-token') {
                        $headers[] = (string)$v;
                    }
                }
            }
        }
        foreach ($headers as $header) {
            if (preg_match('/^\s*Bearer\s+(.+)\s*$/i', $header, $m)) {
                return trim($m[1]);
            }
            if ($header !== '' && !str_contains($header, ' ')) {
                return trim($header);
            }
        }
        if (!empty($this->query['token'])) {
            return trim((string)$this->query['token']);
        }
        return null;
    }
}
```

#### `htdocs/api/core/Response.php`
```php
<?php
declare(strict_types=1);

class Response
{
    public static function json(mixed $data, int $status = 200): never
    {
        http_response_code($status);
        header('Content-Type: application/json; charset=utf-8');
        echo json_encode($data, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        exit;
    }

    public static function error(string $message, int $status = 400, array $details = []): never
    {
        $payload = ['ok' => false, 'error' => $message];
        if (!empty($details)) {
            $payload['details'] = $details;
        }
        self::json($payload, $status);
    }

    public static function success(mixed $data = null, int $status = 200): never
    {
        $payload = ['ok' => true];
        if ($data !== null) {
            $payload['data'] = $data;
        }
        self::json($payload, $status);
    }

    public static function redirect(string $url): never
    {
        header('Location: ' . $url, true, 302);
        exit;
    }
}
```

#### `htdocs/api/core/Validator.php`
```php
<?php
declare(strict_types=1);

class Validator
{
    public static function cleanString(mixed $val, int $maxLen = 500): string
    {
        $str = trim((string)($val ?? ''));
        if (mb_strlen($str) > $maxLen) {
            $str = mb_substr($str, 0, $maxLen);
        }
        return $str;
    }

    public static function isValidUsername(string $username): bool
    {
        return (bool)preg_match('/^[a-zA-Z0-9_]{3,24}$/', $username);
    }

    public static function isValidEmail(string $email): bool
    {
        return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
    }

    public static function isValidUrl(string $url): bool
    {
        if ($url === '') {
            return true;
        }
        if (str_starts_with($url, '/uploads/')) {
            return true;
        }
        $scheme = strtolower((string)parse_url($url, PHP_URL_SCHEME));
        return in_array($scheme, ['http', 'https'], true) && filter_var($url, FILTER_VALIDATE_URL) !== false;
    }

    public static function slugify(string $text): string
    {
        $slug = strtolower(trim($text));
        $slug = preg_replace('/[^a-z0-9]+/', '-', $slug) ?? 'project';
        $slug = trim($slug, '-');
        if ($slug === '') {
            $slug = 'project';
        }
        return $slug . '-' . substr(bin2hex(random_bytes(4)), 0, 6);
    }

    public static function sanitizeArrayOfStrings(mixed $input, int $maxItems = 10, int $maxItemLen = 300): array
    {
        if (!is_array($input)) {
            return [];
        }
        $out = [];
        foreach ($input as $item) {
            $clean = self::cleanString($item, $maxItemLen);
            if ($clean !== '') {
                $out[] = $clean;
            }
            if (count($out) >= $maxItems) {
                break;
            }
        }
        return $out;
    }
}
```

#### `htdocs/api/core/AuthMiddleware.php`
```php
<?php
declare(strict_types=1);

class AuthMiddleware
{
    public static function attachOptional(Request $req, JwtService $jwt, TursoClient $db): void
    {
        $token = $req->bearerToken();
        if ($token === null) {
            return;
        }
        $payload = $jwt->verifyAccessToken($token);
        if ($payload === null) {
            return;
        }
        $user = $db->queryOne(
            'SELECT id, username, email, display_name, bio, creator_role, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$payload['sub']]
        );
        if ($user !== null) {
            $req->user = $user;
        }
    }

    public static function requireAuth(Request $req): array
    {
        if ($req->user === null) {
            Response::error('Authentication required', 401);
        }
        return $req->user;
    }

    public static function requireAdmin(Request $req): array
    {
        $user = self::requireAuth($req);
        if (($user['role'] ?? 'user') !== 'admin') {
            Response::error('Administrator access required', 403);
        }
        return $user;
    }
}
```

#### `htdocs/api/core/Router.php`
```php
<?php
declare(strict_types=1);

class Router
{
    private array $routes = [];

    public function add(string $method, string $pattern, callable $handler): void
    {
        $regex = preg_replace('/\{([a-zA-Z_][a-zA-Z0-9_]*)\}/', '(?P<$1>[^/]+)', $pattern);
        $this->routes[] = [
            'method' => strtoupper($method),
            'regex' => '#^' . $regex . '$#',
            'handler' => $handler,
        ];
    }

    public function dispatch(Request $req): void
    {
        foreach ($this->routes as $route) {
            if ($route['method'] !== $req->method) {
                continue;
            }
            if (preg_match($route['regex'], $req->path, $matches)) {
                $params = [];
                foreach ($matches as $k => $v) {
                    if (is_string($k)) {
                        $params[$k] = urldecode($v);
                    }
                }
                $req->params = $params;
                ($route['handler'])($req);
                return;
            }
        }
        Response::error('Endpoint not found', 404);
    }
}
```

---

### 4. Backend Controllers (`htdocs/api/controllers/`)

#### `htdocs/api/controllers/AuthController.php`
```php
<?php
declare(strict_types=1);

class AuthController
{
    public function __construct(
        private TursoClient $db,
        private JwtService $jwt,
        private array $config
    ) {}

    public function register(Request $req): void
    {
        $username = strtolower(Validator::cleanString($req->input('username'), 24));
        $email = strtolower(Validator::cleanString($req->input('email'), 120));
        $password = (string)$req->input('password', '');
        $displayName = Validator::cleanString($req->input('display_name'), 50);
        $creatorRole = Validator::cleanString($req->input('creator_role', 'Creator'), 40);

        if (!Validator::isValidUsername($username)) {
            Response::error('Username must be 3-24 characters (letters, numbers, underscores)', 422);
        }
        if (!Validator::isValidEmail($email)) {
            Response::error('Valid email address is required', 422);
        }
        if (strlen($password) < 8) {
            Response::error('Password must be at least 8 characters', 422);
        }
        if ($displayName === '') {
            $displayName = $username;
        }

        $allowedRoles = ['Designer', 'Artist', 'Actor', 'Filmmaker', '3D Creator', 'Musician', 'Photographer', 'Writer', 'Creator'];
        if (!in_array($creatorRole, $allowedRoles, true)) {
            $creatorRole = 'Creator';
        }

        $existing = $this->db->queryOne(
            'SELECT id FROM users WHERE username = ? OR email = ?',
            [$username, $email]
        );
        if ($existing !== null) {
            Response::error('Username or email is already taken', 409);
        }

        $userId = TursoClient::uuid();
        $now = TursoClient::now();
        $hash = password_hash($password, PASSWORD_BCRYPT);

        $this->db->execute(
            'INSERT INTO users (id, username, email, password_hash, display_name, creator_role, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
            [$userId, $username, $email, $hash, $displayName, $creatorRole, $now, $now]
        );

        $user = $this->fetchSafeUser($userId);
        $tokens = $this->issueSessionTokens($user);

        Response::success([
            'user' => $user,
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'expires_in' => $this->config['jwt']['access_ttl'],
        ], 201);
    }

    public function login(Request $req): void
    {
        $identifier = strtolower(Validator::cleanString($req->input('identifier'), 120));
        $password = (string)$req->input('password', '');

        if ($identifier === '' || $password === '') {
            Response::error('Identifier and password are required', 422);
        }

        $row = $this->db->queryOne(
            'SELECT * FROM users WHERE username = ? OR email = ?',
            [$identifier, $identifier]
        );

        if ($row === null || empty($row['password_hash']) || !password_verify($password, (string)$row['password_hash'])) {
            Response::error('Invalid credentials', 401);
        }

        $user = $this->fetchSafeUser((string)$row['id']);
        $tokens = $this->issueSessionTokens($user);

        Response::success([
            'user' => $user,
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'expires_in' => $this->config['jwt']['access_ttl'],
        ]);
    }

    public function refresh(Request $req): void
    {
        $rawRefresh = Validator::cleanString($req->input('refresh_token'), 200);
        if ($rawRefresh === '') {
            Response::error('Refresh token is required', 422);
        }

        $hash = hash('sha256', $rawRefresh);
        $row = $this->db->queryOne(
            'SELECT * FROM refresh_tokens WHERE token_hash = ? AND revoked = 0',
            [$hash]
        );

        if ($row === null || strtotime((string)$row['expires_at']) < time()) {
            Response::error('Invalid or expired refresh token', 401);
        }

        $user = $this->fetchSafeUser((string)$row['user_id']);
        if ($user === null) {
            Response::error('User account not found', 401);
        }

        $this->db->execute('UPDATE refresh_tokens SET revoked = 1 WHERE id = ?', [$row['id']]);
        $tokens = $this->issueSessionTokens($user);

        Response::success([
            'user' => $user,
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'expires_in' => $this->config['jwt']['access_ttl'],
        ]);
    }

    public function logout(Request $req): void
    {
        $rawRefresh = Validator::cleanString($req->input('refresh_token'), 200);
        if ($rawRefresh !== '') {
            $hash = hash('sha256', $rawRefresh);
            $this->db->execute('UPDATE refresh_tokens SET revoked = 1 WHERE token_hash = ?', [$hash]);
        }
        Response::success(['logged_out' => true]);
    }

    public function me(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $linked = $this->db->query(
            'SELECT provider, provider_username, created_at FROM oauth_accounts WHERE user_id = ?',
            [$user['id']]
        );
        $unread = $this->db->queryOne(
            'SELECT COUNT(*) AS cnt FROM notifications WHERE user_id = ? AND is_read = 0',
            [$user['id']]
        );
        $user['oauth_providers'] = $linked;
        $user['unread_notifications'] = (int)($unread['cnt'] ?? 0);
        Response::success(['user' => $user]);
    }

    public function changePassword(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $current = (string)$req->input('current_password', '');
        $next = (string)$req->input('new_password', '');

        if (strlen($next) < 8) {
            Response::error('New password must be at least 8 characters', 422);
        }

        $row = $this->db->queryOne('SELECT password_hash FROM users WHERE id = ?', [$user['id']]);
        if (!empty($row['password_hash']) && !password_verify($current, (string)$row['password_hash'])) {
            Response::error('Current password is incorrect', 403);
        }

        $newHash = password_hash($next, PASSWORD_BCRYPT);
        $this->db->execute(
            'UPDATE users SET password_hash = ?, updated_at = ? WHERE id = ?',
            [$newHash, TursoClient::now(), $user['id']]
        );
        $this->db->execute('UPDATE refresh_tokens SET revoked = 1 WHERE user_id = ?', [$user['id']]);

        Response::success(['password_updated' => true]);
    }

    public function issueSessionTokens(array $user): array
    {
        $accessToken = $this->jwt->createAccessToken($user);
        $rawRefresh = bin2hex(random_bytes(32));
        $refreshHash = hash('sha256', $rawRefresh);
        $expiresAt = gmdate('Y-m-d\TH:i:s\Z', time() + (int)$this->config['jwt']['refresh_ttl']);

        $this->db->execute(
            'INSERT INTO refresh_tokens (id, user_id, token_hash, expires_at, revoked, created_at) VALUES (?, ?, ?, ?, 0, ?)',
            [TursoClient::uuid(), $user['id'], $refreshHash, $expiresAt, TursoClient::now()]
        );

        return [
            'access_token' => $accessToken,
            'refresh_token' => $rawRefresh,
        ];
    }

    public function fetchSafeUser(string $userId): ?array
    {
        return $this->db->queryOne(
            'SELECT id, username, email, display_name, bio, creator_role, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$userId]
        );
    }
}
```

#### `htdocs/api/controllers/OAuthController.php`
```php
<?php
declare(strict_types=1);

class OAuthController
{
    private array $supported = ['github', 'x', 'tiktok', 'google', 'facebook'];

    public function __construct(
        private TursoClient $db,
        private AuthController $auth,
        private array $config
    ) {}

    public function redirect(Request $req): void
    {
        $provider = strtolower((string)($req->params['provider'] ?? ''));
        if (!in_array($provider, $this->supported, true)) {
            Response::error('Unsupported OAuth provider', 404);
        }

        $cfg = $this->config['oauth'][$provider] ?? [];
        if (empty($cfg['client_id']) || str_starts_with((string)$cfg['client_id'], 'YOUR_')) {
            Response::error('OAuth provider credentials are not configured', 503);
        }

        $state = bin2hex(random_bytes(24));
        $codeVerifier = rtrim(strtr(base64_encode(random_bytes(32)), '+/', '-_'), '=');
        $codeChallenge = rtrim(strtr(base64_encode(hash('sha256', $codeVerifier, true)), '+/', '-_'), '=');
        $callbackUri = $this->callbackUrl($provider);
        $expiresAt = gmdate('Y-m-d\TH:i:s\Z', time() + 600);
        $linkUserId = $req->user['id'] ?? null;

        $this->db->execute(
            'INSERT INTO oauth_states (state, provider, code_verifier, user_id, redirect_uri, expires_at) VALUES (?, ?, ?, ?, ?, ?)',
            [$state, $provider, $codeVerifier, $linkUserId, $callbackUri, $expiresAt]
        );

        $authUrl = match ($provider) {
            'github' => 'https://github.com/login/oauth/authorize?' . http_build_query([
                'client_id' => $cfg['client_id'],
                'redirect_uri' => $callbackUri,
                'scope' => 'read:user user:email',
                'state' => $state,
            ]),
            'x' => 'https://twitter.com/i/oauth2/authorize?' . http_build_query([
                'response_type' => 'code',
                'client_id' => $cfg['client_id'],
                'redirect_uri' => $callbackUri,
                'scope' => 'users.read tweet.read offline.access',
                'state' => $state,
                'code_challenge' => $codeChallenge,
                'code_challenge_method' => 'S256',
            ]),
            'tiktok' => 'https://www.tiktok.com/v2/auth/authorize/?' . http_build_query([
                'client_key' => $cfg['client_id'],
                'response_type' => 'code',
                'scope' => 'user.info.basic,user.info.profile',
                'redirect_uri' => $callbackUri,
                'state' => $state,
                'code_challenge' => $codeChallenge,
                'code_challenge_method' => 'S256',
            ]),
            'google' => 'https://accounts.google.com/o/oauth2/v2/auth?' . http_build_query([
                'client_id' => $cfg['client_id'],
                'redirect_uri' => $callbackUri,
                'response_type' => 'code',
                'scope' => 'openid email profile',
                'state' => $state,
                'access_type' => 'offline',
                'prompt' => 'select_account',
            ]),
            'facebook' => 'https://www.facebook.com/v19.0/dialog/oauth?' . http_build_query([
                'client_id' => $cfg['client_id'],
                'redirect_uri' => $callbackUri,
                'state' => $state,
                'scope' => 'public_profile,email',
            ]),
        };

        if ($req->queryParam('mode') === 'json') {
            Response::success(['auth_url' => $authUrl]);
        }

        Response::redirect($authUrl);
    }

    public function callback(Request $req): void
    {
        $provider = strtolower((string)($req->params['provider'] ?? ''));
        if (!in_array($provider, $this->supported, true)) {
            Response::error('Unsupported OAuth provider', 404);
        }

        $code = (string)$req->queryParam('code', '');
        $state = (string)$req->queryParam('state', '');
        $oauthError = (string)$req->queryParam('error', '');

        if ($oauthError !== '') {
            $this->redirectFrontendError($oauthError);
        }
        if ($code === '' || $state === '') {
            $this->redirectFrontendError('missing_oauth_parameters');
        }

        $stateRow = $this->db->queryOne(
            'SELECT * FROM oauth_states WHERE state = ? AND provider = ?',
            [$state, $provider]
        );
        if ($stateRow === null) {
            $this->redirectFrontendError('invalid_state');
        }

        $this->db->execute('DELETE FROM oauth_states WHERE state = ?', [$state]);

        if (strtotime((string)$stateRow['expires_at']) < time()) {
            $this->redirectFrontendError('expired_state');
        }

        try {
            $tokenData = $this->exchangeCode(
                $provider,
                $code,
                (string)$stateRow['redirect_uri'],
                (string)$stateRow['code_verifier']
            );
            $profile = $this->fetchProviderProfile($provider, $tokenData['access_token']);
        } catch (Throwable $e) {
            $this->redirectFrontendError('oauth_exchange_failed');
        }

        $existingLink = $this->db->queryOne(
            'SELECT user_id FROM oauth_accounts WHERE provider = ? AND provider_user_id = ?',
            [$provider, $profile['id']]
        );

        $now = TursoClient::now();
        $targetUserId = null;

        if (!empty($stateRow['user_id'])) {
            if ($existingLink !== null && $existingLink['user_id'] !== $stateRow['user_id']) {
                $this->redirectFrontendError('account_already_linked_elsewhere');
            }
            $targetUserId = (string)$stateRow['user_id'];
            if ($existingLink === null) {
                $this->db->execute(
                    'INSERT INTO oauth_accounts (id, user_id, provider, provider_user_id, provider_username, access_token, created_at) VALUES (?, ?, ?, ?, ?, ?, ?)',
                    [TursoClient::uuid(), $targetUserId, $provider, $profile['id'], $profile['username'], $tokenData['access_token'], $now]
                );
            }
        } elseif ($existingLink !== null) {
            $targetUserId = (string)$existingLink['user_id'];
            $this->db->execute(
                'UPDATE oauth_accounts SET provider_username = ?, access_token = ? WHERE provider = ? AND provider_user_id = ?',
                [$profile['username'], $tokenData['access_token'], $provider, $profile['id']]
            );
        } else {
            if (!empty($profile['email'])) {
                $byEmail = $this->db->queryOne('SELECT id FROM users WHERE email = ?', [strtolower($profile['email'])]);
                if ($byEmail !== null) {
                    $targetUserId = (string)$byEmail['id'];
                }
            }

            if ($targetUserId === null) {
                $targetUserId = TursoClient::uuid();
                $username = $this->generateUniqueUsername($profile['username'] ?: $profile['name']);
                $email = !empty($profile['email']) ? strtolower($profile['email']) : null;
                $displayName = Validator::cleanString($profile['name'] ?: $username, 50);

                $this->db->execute(
                    'INSERT INTO users (id, username, email, display_name, bio, avatar_url, creator_role, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)',
                    [
                        $targetUserId,
                        $username,
                        $email,
                        $displayName,
                        Validator::cleanString($profile['bio'] ?? '', 280),
                        Validator::cleanString($profile['avatar'] ?? '', 400),
                        'Creator',
                        $now,
                        $now,
                    ]
                );
            }

            $this->db->execute(
                'INSERT INTO oauth_accounts (id, user_id, provider, provider_user_id, provider_username, access_token, created_at) VALUES (?, ?, ?, ?, ?, ?, ?)',
                [TursoClient::uuid(), $targetUserId, $provider, $profile['id'], $profile['username'], $tokenData['access_token'], $now]
            );
        }

        $user = $this->auth->fetchSafeUser($targetUserId);
        $tokens = $this->auth->issueSessionTokens($user);

        if (str_contains((string)($_SERVER['HTTP_ACCEPT'] ?? ''), 'application/json')) {
            Response::success([
                'user' => $user,
                'access_token' => $tokens['access_token'],
                'refresh_token' => $tokens['refresh_token'],
            ]);
        }

        $fragment = http_build_query([
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'provider' => $provider,
        ]);
        Response::redirect(rtrim($this->config['app_url'], '/') . '/#oauth=' . $fragment);
    }

    public function unlink(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $provider = strtolower((string)($req->params['provider'] ?? ''));

        $row = $this->db->queryOne('SELECT password_hash FROM users WHERE id = ?', [$user['id']]);
        $links = $this->db->query('SELECT provider FROM oauth_accounts WHERE user_id = ?', [$user['id']]);

        if (empty($row['password_hash']) && count($links) <= 1) {
            Response::error('Set a password or link another login method before unlinking', 422);
        }

        $this->db->execute(
            'DELETE FROM oauth_accounts WHERE user_id = ? AND provider = ?',
            [$user['id'], $provider]
        );
        Response::success(['unlinked' => $provider]);
    }

    private function exchangeCode(string $provider, string $code, string $redirectUri, string $codeVerifier): array
    {
        $cfg = $this->config['oauth'][$provider];
        $headers = ['Accept: application/json'];
        $url = '';
        $postFields = [];

        switch ($provider) {
            case 'github':
                $url = 'https://github.com/login/oauth/access_token';
                $postFields = [
                    'client_id' => $cfg['client_id'],
                    'client_secret' => $cfg['client_secret'],
                    'code' => $code,
                    'redirect_uri' => $redirectUri,
                ];
                break;
            case 'x':
                $url = 'https://api.twitter.com/2/oauth2/token';
                $headers[] = 'Authorization: Basic ' . base64_encode($cfg['client_id'] . ':' . $cfg['client_secret']);
                $postFields = [
                    'code' => $code,
                    'grant_type' => 'authorization_code',
                    'redirect_uri' => $redirectUri,
                    'code_verifier' => $codeVerifier,
                ];
                break;
            case 'tiktok':
                $url = 'https://open.tiktokapis.com/v2/oauth/token/';
                $postFields = [
                    'client_key' => $cfg['client_id'],
                    'client_secret' => $cfg['client_secret'],
                    'code' => $code,
                    'grant_type' => 'authorization_code',
                    'redirect_uri' => $redirectUri,
                    'code_verifier' => $codeVerifier,
                ];
                break;
            case 'google':
                $url = 'https://oauth2.googleapis.com/token';
                $postFields = [
                    'client_id' => $cfg['client_id'],
                    'client_secret' => $cfg['client_secret'],
                    'code' => $code,
                    'grant_type' => 'authorization_code',
                    'redirect_uri' => $redirectUri,
                ];
                break;
            case 'facebook':
                $url = 'https://graph.facebook.com/v19.0/oauth/access_token';
                $postFields = [
                    'client_id' => $cfg['client_id'],
                    'client_secret' => $cfg['client_secret'],
                    'code' => $code,
                    'redirect_uri' => $redirectUri,
                ];
                break;
        }

        $res = $this->httpRequest('POST', $url, http_build_query($postFields), $headers);
        if (empty($res['access_token'])) {
            throw new RuntimeException('Access token missing in provider response');
        }
        return $res;
    }

    private function fetchProviderProfile(string $provider, string $token): array
    {
        $authHeader = ['Authorization: Bearer ' . $token, 'Accept: application/json', 'User-Agent: FlinchCreators/1.0'];

        if ($provider === 'github') {
            $u = $this->httpRequest('GET', 'https://api.github.com/user', null, $authHeader);
            $email = $u['email'] ?? '';
            if ($email === '' || $email === null) {
                $emails = $this->httpRequest('GET', 'https://api.github.com/user/emails', null, $authHeader);
                if (is_array($emails)) {
                    foreach ($emails as $item) {
                        if (!empty($item['primary']) && !empty($item['verified'])) {
                            $email = (string)$item['email'];
                            break;
                        }
                    }
                }
            }
            return [
                'id' => (string)($u['id'] ?? ''),
                'username' => (string)($u['login'] ?? ''),
                'name' => (string)($u['name'] ?: ($u['login'] ?? '')),
                'email' => (string)$email,
                'avatar' => (string)($u['avatar_url'] ?? ''),
                'bio' => (string)($u['bio'] ?? ''),
            ];
        }

        if ($provider === 'x') {
            $res = $this->httpRequest('GET', 'https://api.twitter.com/2/users/me?user.fields=profile_image_url,description', null, $authHeader);
            $u = $res['data'] ?? [];
            return [
                'id' => (string)($u['id'] ?? ''),
                'username' => (string)($u['username'] ?? ''),
                'name' => (string)($u['name'] ?? ''),
                'email' => '',
                'avatar' => str_replace('_normal', '_400x400', (string)($u['profile_image_url'] ?? '')),
                'bio' => (string)($u['description'] ?? ''),
            ];
        }

        if ($provider === 'tiktok') {
            $res = $this->httpRequest('GET', 'https://open.tiktokapis.com/v2/user/info/?fields=open_id,avatar_url,display_name,bio_description', null, $authHeader);
            $u = $res['data']['user'] ?? [];
            return [
                'id' => (string)($u['open_id'] ?? ''),
                'username' => (string)($u['display_name'] ?? 'creator'),
                'name' => (string)($u['display_name'] ?? 'TikTok Creator'),
                'email' => '',
                'avatar' => (string)($u['avatar_url'] ?? ''),
                'bio' => (string)($u['bio_description'] ?? ''),
            ];
        }

        if ($provider === 'google') {
            $u = $this->httpRequest('GET', 'https://www.googleapis.com/oauth2/v2/userinfo', null, $authHeader);
            $email = (string)($u['email'] ?? '');
            return [
                'id' => (string)($u['id'] ?? ''),
                'username' => explode('@', $email)[0] ?: 'creator',
                'name' => (string)($u['name'] ?? ''),
                'email' => $email,
                'avatar' => (string)($u['picture'] ?? ''),
                'bio' => '',
            ];
        }

        $u = $this->httpRequest('GET', 'https://graph.facebook.com/v19.0/me?fields=id,name,email,picture.type(large)&access_token=' . urlencode($token), null, ['Accept: application/json']);
        return [
            'id' => (string)($u['id'] ?? ''),
            'username' => (string)($u['name'] ?? 'creator'),
            'name' => (string)($u['name'] ?? ''),
            'email' => (string)($u['email'] ?? ''),
            'avatar' => (string)($u['picture']['data']['url'] ?? ''),
            'bio' => '',
        ];
    }

    private function httpRequest(string $method, string $url, ?string $body, array $headers): array
    {
        $ch = curl_init($url);
        $opts = [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => 15,
            CURLOPT_SSL_VERIFYPEER => true,
            CURLOPT_HTTPHEADER => $headers,
        ];
        if ($method === 'POST') {
            $opts[CURLOPT_POST] = true;
            $opts[CURLOPT_POSTFIELDS] = $body ?? '';
        }
        curl_setopt_array($ch, $opts);
        $raw = curl_exec($ch);
        $err = curl_error($ch);
        curl_close($ch);

        if ($raw === false) {
            throw new RuntimeException('OAuth HTTP error: ' . $err);
        }
        $decoded = json_decode($raw, true);
        return is_array($decoded) ? $decoded : [];
    }

    private function generateUniqueUsername(string $seed): string
    {
        $base = strtolower(preg_replace('/[^a-zA-Z0-9_]/', '', $seed) ?? '');
        if (strlen($base) < 3) {
            $base = 'creator';
        }
        $base = substr($base, 0, 18);
        $candidate = $base;
        $attempt = 0;
        while ($this->db->queryOne('SELECT id FROM users WHERE username = ?', [$candidate]) !== null) {
            $attempt++;
            $candidate = $base . random_int(10, 9999);
            if ($attempt > 10) {
                $candidate = 'flinch_' . substr(bin2hex(random_bytes(4)), 0, 8);
                break;
            }
        }
        return $candidate;
    }

    private function callbackUrl(string $provider): string
    {
        return rtrim($this->config['app_url'], '/') . '/api/oauth/' . $provider . '/callback';
    }

    private function redirectFrontendError(string $errorCode): never
    {
        Response::redirect(rtrim($this->config['app_url'], '/') . '/#oauth_error=' . urlencode($errorCode));
    }
}
```

#### `htdocs/api/controllers/UserController.php`
```php
<?php
declare(strict_types=1);

class UserController
{
    public function __construct(private TursoClient $db) {}

    public function listCreators(Request $req): void
    {
        $role = Validator::cleanString($req->queryParam('role', ''), 40);
        $verified = $req->queryParam('verified', '');
        $q = Validator::cleanString($req->queryParam('q', ''), 80);
        $limit = min(50, max(1, (int)$req->queryParam('limit', 20)));
        $offset = max(0, (int)$req->queryParam('offset', 0));

        $where = ['1=1'];
        $params = [];

        if ($role !== '' && strtolower($role) !== 'all') {
            $where[] = 'creator_role = ?';
            $params[] = $role;
        }
        if ($verified === '1' || $verified === 'true') {
            $where[] = 'is_verified = 1';
        }
        if ($q !== '') {
            $where[] = '(username LIKE ? OR display_name LIKE ? OR bio LIKE ? OR creator_role LIKE ?)';
            $like = '%' . $q . '%';
            array_push($params, $like, $like, $like, $like);
        }

        $params[] = $limit;
        $params[] = $offset;

        $sql = 'SELECT id, username, display_name, bio, creator_role, avatar_url, banner_url, is_verified, verification_tier, followers_count, following_count, posts_count, projects_count FROM users WHERE ' . implode(' AND ', $where) . ' ORDER BY is_verified DESC, followers_count DESC LIMIT ? OFFSET ?';
        $creators = $this->db->query($sql, $params);

        if ($req->user !== null && !empty($creators)) {
            $ids = array_column($creators, 'id');
            $placeholders = implode(',', array_fill(0, count($ids), '?'));
            $followingRows = $this->db->query(
                'SELECT following_id FROM follows WHERE follower_id = ? AND following_id IN (' . $placeholders . ')',
                array_merge([$req->user['id']], $ids)
            );
            $followingSet = array_flip(array_column($followingRows, 'following_id'));
            foreach ($creators as &$c) {
                $c['is_following'] = isset($followingSet[$c['id']]);
            }
        }

        Response::success(['creators' => $creators]);
    }

    public function profile(Request $req): void
    {
        $username = strtolower((string)($req->params['username'] ?? ''));
        $creator = $this->db->queryOne(
            'SELECT id, username, display_name, bio, creator_role, avatar_url, banner_url, website_url, location, is_verified, verification_tier, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE username = ?',
            [$username]
        );
        if ($creator === null) {
            Response::error('Creator not found', 404);
        }

        $isFollowing = false;
        if ($req->user !== null) {
            $follow = $this->db->queryOne(
                'SELECT 1 AS f FROM follows WHERE follower_id = ? AND following_id = ?',
                [$req->user['id'], $creator['id']]
            );
            $isFollowing = $follow !== null;
        }
        $creator['is_following'] = $isFollowing;

        Response::success(['creator' => $creator]);
    }

    public function updateProfile(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $displayName = Validator::cleanString($req->input('display_name', $user['display_name']), 50);
        $bio = Validator::cleanString($req->input('bio', $user['bio']), 280);
        $creatorRole = Validator::cleanString($req->input('creator_role', $user['creator_role']), 40);
        $avatarUrl = Validator::cleanString($req->input('avatar_url', $user['avatar_url']), 400);
        $bannerUrl = Validator::cleanString($req->input('banner_url', $user['banner_url']), 400);
        $websiteUrl = Validator::cleanString($req->input('website_url', $user['website_url']), 200);
        $location = Validator::cleanString($req->input('location', $user['location']), 80);

        if ($displayName === '') {
            Response::error('Display name cannot be empty', 422);
        }
        if (!Validator::isValidUrl($avatarUrl) || !Validator::isValidUrl($bannerUrl) || !Validator::isValidUrl($websiteUrl)) {
            Response::error('One or more URLs are invalid', 422);
        }

        $this->db->execute(
            'UPDATE users SET display_name = ?, bio = ?, creator_role = ?, avatar_url = ?, banner_url = ?, website_url = ?, location = ?, updated_at = ? WHERE id = ?',
            [$displayName, $bio, $creatorRole, $avatarUrl, $bannerUrl, $websiteUrl, $location, TursoClient::now(), $user['id']]
        );

        $updated = $this->db->queryOne(
            'SELECT id, username, email, display_name, bio, creator_role, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$user['id']]
        );
        Response::success(['user' => $updated]);
    }

    public function followers(Request $req): void
    {
        $username = strtolower((string)($req->params['username'] ?? ''));
        $target = $this->db->queryOne('SELECT id FROM users WHERE username = ?', [$username]);
        if ($target === null) {
            Response::error('Creator not found', 404);
        }

        $rows = $this->db->query(
            'SELECT u.id, u.username, u.display_name, u.bio, u.creator_role, u.avatar_url, u.is_verified, u.verification_tier FROM follows f JOIN users u ON u.id = f.follower_id WHERE f.following_id = ? ORDER BY f.created_at DESC LIMIT 100',
            [$target['id']]
        );
        Response::success(['followers' => $rows]);
    }

    public function following(Request $req): void
    {
        $username = strtolower((string)($req->params['username'] ?? ''));
        $target = $this->db->queryOne('SELECT id FROM users WHERE username = ?', [$username]);
        if ($target === null) {
            Response::error('Creator not found', 404);
        }

        $rows = $this->db->query(
            'SELECT u.id, u.username, u.display_name, u.bio, u.creator_role, u.avatar_url, u.is_verified, u.verification_tier FROM follows f JOIN users u ON u.id = f.following_id WHERE f.follower_id = ? ORDER BY f.created_at DESC LIMIT 100',
            [$target['id']]
        );
        Response::success(['following' => $rows]);
    }
}
```

#### `htdocs/api/controllers/PostController.php`
```php
<?php
declare(strict_types=1);

class PostController
{
    public function __construct(private TursoClient $db) {}

    public function feed(Request $req): void
    {
        $tab = (string)$req->queryParam('tab', 'for-you');
        $username = strtolower(Validator::cleanString($req->queryParam('username', ''), 24));
        $category = Validator::cleanString($req->queryParam('category', ''), 40);
        $limit = min(40, max(1, (int)$req->queryParam('limit', 20)));
        $offset = max(0, (int)$req->queryParam('offset', 0));

        $where = ['p.parent_id IS NULL'];
        $params = [];

        if ($username !== '') {
            $where[] = 'u.username = ?';
            $params[] = $username;
        } elseif ($tab === 'following') {
            $user = AuthMiddleware::requireAuth($req);
            $where[] = '(p.user_id = ? OR p.user_id IN (SELECT following_id FROM follows WHERE follower_id = ?))';
            $params[] = $user['id'];
            $params[] = $user['id'];
        }

        if ($category !== '' && strtolower($category) !== 'all') {
            $where[] = 'p.category = ?';
            $params[] = $category;
        }

        $params[] = $limit;
        $params[] = $offset;

        $sql = 'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier, pr.title AS project_title, pr.slug AS project_slug, pr.cover_url AS project_cover, pr.discipline AS project_discipline FROM posts p JOIN users u ON u.id = p.user_id LEFT JOIN projects pr ON pr.id = p.project_id WHERE ' . implode(' AND ', $where) . ' ORDER BY p.created_at DESC LIMIT ? OFFSET ?';
        $posts = $this->db->query($sql, $params);
        $posts = $this->hydratePosts($posts, $req->user['id'] ?? null);

        Response::success(['posts' => $posts]);
    }

    public function show(Request $req): void
    {
        $postId = (string)($req->params['id'] ?? '');
        $post = $this->db->queryOne(
            'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier, pr.title AS project_title, pr.slug AS project_slug, pr.cover_url AS project_cover, pr.discipline AS project_discipline FROM posts p JOIN users u ON u.id = p.user_id LEFT JOIN projects pr ON pr.id = p.project_id WHERE p.id = ?',
            [$postId]
        );
        if ($post === null) {
            Response::error('Post not found', 404);
        }

        $this->db->execute('UPDATE posts SET views_count = views_count + 1 WHERE id = ?', [$postId]);

        $replies = $this->db->query(
            'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM posts p JOIN users u ON u.id = p.user_id WHERE p.parent_id = ? ORDER BY p.created_at ASC LIMIT 100',
            [$postId]
        );

        $hydrated = $this->hydratePosts(array_merge([$post], $replies), $req->user['id'] ?? null);
        $main = array_shift($hydrated);

        Response::success([
            'post' => $main,
            'replies' => $hydrated,
        ]);
    }

    public function create(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $content = Validator::cleanString($req->input('content', ''), 1000);
        $category = Validator::cleanString($req->input('category', 'Update'), 40);
        $projectId = $req->input('project_id');
        $parentId = $req->input('parent_id');
        $mediaUrls = Validator::sanitizeArrayOfStrings($req->input('media_urls', []), 4, 400);

        if ($content === '' && empty($mediaUrls)) {
            Response::error('Post content or media is required', 422);
        }

        foreach ($mediaUrls as $mUrl) {
            if (!Validator::isValidUrl($mUrl)) {
                Response::error('Invalid media URL provided', 422);
            }
        }

        $parentRow = null;
        if (!empty($parentId)) {
            $parentRow = $this->db->queryOne('SELECT id, user_id FROM posts WHERE id = ?', [$parentId]);
            if ($parentRow === null) {
                Response::error('Parent post not found', 404);
            }
        } else {
            $parentId = null;
        }

        if (!empty($projectId)) {
            $proj = $this->db->queryOne('SELECT id FROM projects WHERE id = ?', [$projectId]);
            if ($proj === null) {
                Response::error('Linked project not found', 404);
            }
        } else {
            $projectId = null;
        }

        $postId = TursoClient::uuid();
        $now = TursoClient::now();

        $stmts = [
            [
                'sql' => 'INSERT INTO posts (id, user_id, project_id, parent_id, content, media_urls, category, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [$postId, $user['id'], $projectId, $parentId, $content, json_encode($mediaUrls), $category, $now, $now],
            ],
            [
                'sql' => 'UPDATE users SET posts_count = posts_count + 1 WHERE id = ?',
                'params' => [$user['id']],
            ],
        ];

        if ($parentRow !== null) {
            $stmts[] = [
                'sql' => 'UPDATE posts SET replies_count = replies_count + 1 WHERE id = ?',
                'params' => [$parentId],
            ];
            if ($parentRow['user_id'] !== $user['id']) {
                $stmts[] = [
                    'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                    'params' => [
                        TursoClient::uuid(),
                        $parentRow['user_id'],
                        $user['id'],
                        'reply',
                        'post',
                        $postId,
                        $user['display_name'] . ' replied to your update',
                        $now,
                    ],
                ];
            }
        }

        $this->db->batch($stmts);
        $this->notifyMentions($content, $user, $postId, $now);

        $created = $this->db->queryOne(
            'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier, pr.title AS project_title, pr.slug AS project_slug, pr.cover_url AS project_cover, pr.discipline AS project_discipline FROM posts p JOIN users u ON u.id = p.user_id LEFT JOIN projects pr ON pr.id = p.project_id WHERE p.id = ?',
            [$postId]
        );
        $hydrated = $this->hydratePosts([$created], $user['id']);

        Response::success(['post' => $hydrated[0]], 201);
    }

    public function delete(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $postId = (string)($req->params['id'] ?? '');

        $post = $this->db->queryOne('SELECT id, user_id, parent_id, repost_of_id FROM posts WHERE id = ?', [$postId]);
        if ($post === null) {
            Response::error('Post not found', 404);
        }
        if ($post['user_id'] !== $user['id'] && ($user['role'] ?? 'user') !== 'admin') {
            Response::error('Not authorized to delete this post', 403);
        }

        $stmts = [
            ['sql' => 'DELETE FROM posts WHERE id = ?', 'params' => [$postId]],
            ['sql' => 'UPDATE users SET posts_count = MAX(0, posts_count - 1) WHERE id = ?', 'params' => [$post['user_id']]],
        ];
        if (!empty($post['parent_id'])) {
            $stmts[] = ['sql' => 'UPDATE posts SET replies_count = MAX(0, replies_count - 1) WHERE id = ?', 'params' => [$post['parent_id']]];
        }
        if (!empty($post['repost_of_id'])) {
            $stmts[] = ['sql' => 'UPDATE posts SET reposts_count = MAX(0, reposts_count - 1) WHERE id = ?', 'params' => [$post['repost_of_id']]];
        }

        $this->db->batch($stmts);
        Response::success(['deleted' => true]);
    }

    private function hydratePosts(array $posts, ?string $viewerId): array
    {
        if (empty($posts)) {
            return [];
        }

        $postIds = array_column($posts, 'id');
        $repostIds = array_values(array_filter(array_column($posts, 'repost_of_id')));
        $repostMap = [];

        if (!empty($repostIds)) {
            $ph = implode(',', array_fill(0, count($repostIds), '?'));
            $origRows = $this->db->query(
                'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM posts p JOIN users u ON u.id = p.user_id WHERE p.id IN (' . $ph . ')',
                $repostIds
            );
            foreach ($origRows as $r) {
                $r['media_urls'] = json_decode((string)$r['media_urls'], true) ?: [];
                $repostMap[$r['id']] = $r;
            }
        }

        $likedSet = [];
        $bookmarkedSet = [];
        $repostedSet = [];

        if ($viewerId !== null) {
            $allCheckIds = array_values(array_unique(array_merge($postIds, $repostIds)));
            $ph = implode(',', array_fill(0, count($allCheckIds), '?'));

            $likes = $this->db->query(
                'SELECT target_id FROM likes WHERE user_id = ? AND target_type = ? AND target_id IN (' . $ph . ')',
                array_merge([$viewerId, 'post'], $allCheckIds)
            );
            $likedSet = array_flip(array_column($likes, 'target_id'));

            $bookmarks = $this->db->query(
                'SELECT target_id FROM bookmarks WHERE user_id = ? AND target_type = ? AND target_id IN (' . $ph . ')',
                array_merge([$viewerId, 'post'], $allCheckIds)
            );
            $bookmarkedSet = array_flip(array_column($bookmarks, 'target_id'));

            $reposts = $this->db->query(
                'SELECT repost_of_id FROM posts WHERE user_id = ? AND repost_of_id IN (' . $ph . ')',
                array_merge([$viewerId], $allCheckIds)
            );
            $repostedSet = array_flip(array_column($reposts, 'repost_of_id'));
        }

        foreach ($posts as &$p) {
            $p['media_urls'] = json_decode((string)$p['media_urls'], true) ?: [];
            $p['is_liked'] = isset($likedSet[$p['id']]);
            $p['is_bookmarked'] = isset($bookmarkedSet[$p['id']]);
            $p['is_reposted'] = isset($repostedSet[$p['id']]);
            if (!empty($p['repost_of_id']) && isset($repostMap[$p['repost_of_id']])) {
                $orig = $repostMap[$p['repost_of_id']];
                $orig['is_liked'] = isset($likedSet[$orig['id']]);
                $orig['is_bookmarked'] = isset($bookmarkedSet[$orig['id']]);
                $orig['is_reposted'] = isset($repostedSet[$orig['id']]);
                $p['repost_of'] = $orig;
            }
        }

        return $posts;
    }

    private function notifyMentions(string $content, array $actor, string $postId, string $now): void
    {
        if (!preg_match_all('/@([a-zA-Z0-9_]{3,24})/', $content, $matches)) {
            return;
        }
        $usernames = array_unique(array_map('strtolower', array_slice($matches[1], 0, 5)));
        $ph = implode(',', array_fill(0, count($usernames), '?'));
        $targets = $this->db->query('SELECT id FROM users WHERE username IN (' . $ph . ')', $usernames);

        foreach ($targets as $t) {
            if ($t['id'] === $actor['id']) {
                continue;
            }
            $this->db->execute(
                'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                [
                    TursoClient::uuid(),
                    $t['id'],
                    $actor['id'],
                    'mention',
                    'post',
                    $postId,
                    $actor['display_name'] . ' mentioned you in a post',
                    $now,
                ]
            );
        }
    }
}
```

#### `htdocs/api/controllers/ProjectController.php`
```php
<?php
declare(strict_types=1);

class ProjectController
{
    public function __construct(private TursoClient $db) {}

    public function index(Request $req): void
    {
        $discipline = Validator::cleanString($req->queryParam('discipline', ''), 40);
        $username = strtolower(Validator::cleanString($req->queryParam('username', ''), 24));
        $status = Validator::cleanString($req->queryParam('status', 'published'), 20);
        $featured = $req->queryParam('featured', '');
        $q = Validator::cleanString($req->queryParam('q', ''), 80);
        $limit = min(40, max(1, (int)$req->queryParam('limit', 20)));
        $offset = max(0, (int)$req->queryParam('offset', 0));

        $where = [];
        $params = [];

        if ($status === 'all' && $req->user !== null && $username === $req->user['username']) {
            $where[] = '1=1';
        } else {
            $where[] = 'pr.status = ?';
            $params[] = 'published';
        }

        if ($discipline !== '' && strtolower($discipline) !== 'all') {
            $where[] = 'pr.discipline = ?';
            $params[] = $discipline;
        }
        if ($username !== '') {
            $where[] = 'u.username = ?';
            $params[] = $username;
        }
        if ($featured === '1') {
            $where[] = 'pr.featured = 1';
        }
        if ($q !== '') {
            $where[] = '(pr.title LIKE ? OR pr.summary LIKE ? OR pr.tags LIKE ?)';
            $like = '%' . $q . '%';
            array_push($params, $like, $like, $like);
        }

        $params[] = $limit;
        $params[] = $offset;

        $sql = 'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM projects pr JOIN users u ON u.id = pr.user_id WHERE ' . implode(' AND ', $where) . ' ORDER BY pr.featured DESC, pr.created_at DESC LIMIT ? OFFSET ?';
        $projects = $this->db->query($sql, $params);
        $projects = $this->hydrateProjects($projects, $req->user['id'] ?? null);

        Response::success(['projects' => $projects]);
    }

    public function show(Request $req): void
    {
        $key = (string)($req->params['slug'] ?? '');
        $project = $this->db->queryOne(
            'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM projects pr JOIN users u ON u.id = pr.user_id WHERE pr.id = ? OR pr.slug = ?',
            [$key, $key]
        );
        if ($project === null) {
            Response::error('Project not found', 404);
        }

        if ($project['status'] !== 'published' && ($req->user['id'] ?? '') !== $project['user_id']) {
            Response::error('Project not found', 404);
        }

        $this->db->execute('UPDATE projects SET views_count = views_count + 1 WHERE id = ?', [$project['id']]);
        $hydrated = $this->hydrateProjects([$project], $req->user['id'] ?? null);

        $comments = $this->db->query(
            'SELECT c.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM project_comments c JOIN users u ON u.id = c.user_id WHERE c.project_id = ? ORDER BY c.created_at ASC LIMIT 100',
            [$project['id']]
        );

        Response::success([
            'project' => $hydrated[0],
            'comments' => $comments,
        ]);
    }

    public function create(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $title = Validator::cleanString($req->input('title', ''), 120);
        $summary = Validator::cleanString($req->input('summary', ''), 280);
        $description = Validator::cleanString($req->input('description', ''), 8000);
        $discipline = Validator::cleanString($req->input('discipline', $user['creator_role']), 40);
        $coverUrl = Validator::cleanString($req->input('cover_url', ''), 400);
        $externalUrl = Validator::cleanString($req->input('external_url', ''), 300);
        $status = in_array($req->input('status'), ['draft', 'published'], true) ? (string)$req->input('status') : 'published';
        $mediaUrls = Validator::sanitizeArrayOfStrings($req->input('media_urls', []), 8, 400);
        $tags = Validator::sanitizeArrayOfStrings($req->input('tags', []), 8, 30);

        if ($title === '') {
            Response::error('Project title is required', 422);
        }
        if (!Validator::isValidUrl($coverUrl) || !Validator::isValidUrl($externalUrl)) {
            Response::error('Invalid cover or external URL', 422);
        }

        $id = TursoClient::uuid();
        $slug = Validator::slugify($title);
        $now = TursoClient::now();

        $stmts = [
            [
                'sql' => 'INSERT INTO projects (id, user_id, title, slug, summary, description, discipline, cover_url, media_urls, tags, external_url, status, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    $id,
                    $user['id'],
                    $title,
                    $slug,
                    $summary,
                    $description,
                    $discipline,
                    $coverUrl,
                    json_encode($mediaUrls),
                    json_encode($tags),
                    $externalUrl,
                    $status,
                    $now,
                    $now,
                ],
            ],
            [
                'sql' => 'UPDATE users SET projects_count = projects_count + 1 WHERE id = ?',
                'params' => [$user['id']],
            ],
        ];

        $this->db->batch($stmts);

        $created = $this->db->queryOne(
            'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM projects pr JOIN users u ON u.id = pr.user_id WHERE pr.id = ?',
            [$id]
        );
        $hydrated = $this->hydrateProjects([$created], $user['id']);

        Response::success(['project' => $hydrated[0]], 201);
    }

    public function update(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $id = (string)($req->params['id'] ?? '');

        $existing = $this->db->queryOne('SELECT * FROM projects WHERE id = ?', [$id]);
        if ($existing === null) {
            Response::error('Project not found', 404);
        }
        if ($existing['user_id'] !== $user['id'] && ($user['role'] ?? 'user') !== 'admin') {
            Response::error('Not authorized to edit this project', 403);
        }

        $title = Validator::cleanString($req->input('title', $existing['title']), 120);
        $summary = Validator::cleanString($req->input('summary', $existing['summary']), 280);
        $description = Validator::cleanString($req->input('description', $existing['description']), 8000);
        $discipline = Validator::cleanString($req->input('discipline', $existing['discipline']), 40);
        $coverUrl = Validator::cleanString($req->input('cover_url', $existing['cover_url']), 400);
        $externalUrl = Validator::cleanString($req->input('external_url', $existing['external_url']), 300);
        $status = in_array($req->input('status'), ['draft', 'published', 'archived'], true) ? (string)$req->input('status') : $existing['status'];
        $mediaUrls = $req->input('media_urls') !== null
            ? json_encode(Validator::sanitizeArrayOfStrings($req->input('media_urls'), 8, 400))
            : $existing['media_urls'];
        $tags = $req->input('tags') !== null
            ? json_encode(Validator::sanitizeArrayOfStrings($req->input('tags'), 8, 30))
            : $existing['tags'];

        if ($title === '') {
            Response::error('Title cannot be empty', 422);
        }

        $this->db->execute(
            'UPDATE projects SET title = ?, summary = ?, description = ?, discipline = ?, cover_url = ?, media_urls = ?, tags = ?, external_url = ?, status = ?, updated_at = ? WHERE id = ?',
            [$title, $summary, $description, $discipline, $coverUrl, $mediaUrls, $tags, $externalUrl, $status, TursoClient::now(), $id]
        );

        $updated = $this->db->queryOne(
            'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM projects pr JOIN users u ON u.id = pr.user_id WHERE pr.id = ?',
            [$id]
        );
        $hydrated = $this->hydrateProjects([$updated], $user['id']);

        Response::success(['project' => $hydrated[0]]);
    }

    public function delete(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $id = (string)($req->params['id'] ?? '');

        $existing = $this->db->queryOne('SELECT id, user_id FROM projects WHERE id = ?', [$id]);
        if ($existing === null) {
            Response::error('Project not found', 404);
        }
        if ($existing['user_id'] !== $user['id'] && ($user['role'] ?? 'user') !== 'admin') {
            Response::error('Not authorized to delete this project', 403);
        }

        $this->db->batch([
            ['sql' => 'DELETE FROM projects WHERE id = ?', 'params' => [$id]],
            ['sql' => 'UPDATE users SET projects_count = MAX(0, projects_count - 1) WHERE id = ?', 'params' => [$existing['user_id']]],
        ]);

        Response::success(['deleted' => true]);
    }

    public function addComment(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $projectId = (string)($req->params['id'] ?? '');
        $content = Validator::cleanString($req->input('content', ''), 600);

        if ($content === '') {
            Response::error('Comment content is required', 422);
        }

        $project = $this->db->queryOne('SELECT id, user_id, title FROM projects WHERE id = ?', [$projectId]);
        if ($project === null) {
            Response::error('Project not found', 404);
        }

        $commentId = TursoClient::uuid();
        $now = TursoClient::now();

        $stmts = [
            [
                'sql' => 'INSERT INTO project_comments (id, project_id, user_id, content, created_at) VALUES (?, ?, ?, ?, ?)',
                'params' => [$commentId, $projectId, $user['id'], $content, $now],
            ],
            [
                'sql' => 'UPDATE projects SET comments_count = comments_count + 1 WHERE id = ?',
                'params' => [$projectId],
            ],
        ];

        if ($project['user_id'] !== $user['id']) {
            $stmts[] = [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $project['user_id'],
                    $user['id'],
                    'comment',
                    'project',
                    $projectId,
                    $user['display_name'] . ' commented on "' . $project['title'] . '"',
                    $now,
                ],
            ];
        }

        $this->db->batch($stmts);

        $comment = $this->db->queryOne(
            'SELECT c.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM project_comments c JOIN users u ON u.id = c.user_id WHERE c.id = ?',
            [$commentId]
        );
        Response::success(['comment' => $comment], 201);
    }

    private function hydrateProjects(array $projects, ?string $viewerId): array
    {
        if (empty($projects)) {
            return [];
        }

        $ids = array_column($projects, 'id');
        $likedSet = [];
        $bookmarkedSet = [];

        if ($viewerId !== null) {
            $ph = implode(',', array_fill(0, count($ids), '?'));
            $likes = $this->db->query(
                'SELECT target_id FROM likes WHERE user_id = ? AND target_type = ? AND target_id IN (' . $ph . ')',
                array_merge([$viewerId, 'project'], $ids)
            );
            $likedSet = array_flip(array_column($likes, 'target_id'));

            $bookmarks = $this->db->query(
                'SELECT target_id FROM bookmarks WHERE user_id = ? AND target_type = ? AND target_id IN (' . $ph . ')',
                array_merge([$viewerId, 'project'], $ids)
            );
            $bookmarkedSet = array_flip(array_column($bookmarks, 'target_id'));
        }

        foreach ($projects as &$pr) {
            $pr['media_urls'] = json_decode((string)$pr['media_urls'], true) ?: [];
            $pr['tags'] = json_decode((string)$pr['tags'], true) ?: [];
            $pr['is_liked'] = isset($likedSet[$pr['id']]);
            $pr['is_bookmarked'] = isset($bookmarkedSet[$pr['id']]);
        }
        return $projects;
    }
}
```

#### `htdocs/api/controllers/InteractionController.php`
```php
<?php
declare(strict_types=1);

class InteractionController
{
    public function __construct(private TursoClient $db) {}

    public function toggleLike(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $targetType = (string)$req->input('target_type', 'post');
        $targetId = Validator::cleanString($req->input('target_id', ''), 64);

        if (!in_array($targetType, ['post', 'project'], true) || $targetId === '') {
            Response::error('Invalid target_type or target_id', 422);
        }

        $table = $targetType === 'post' ? 'posts' : 'projects';
        $target = $this->db->queryOne('SELECT id, user_id FROM ' . $table . ' WHERE id = ?', [$targetId]);
        if ($target === null) {
            Response::error('Target not found', 404);
        }

        $existing = $this->db->queryOne(
            'SELECT id FROM likes WHERE user_id = ? AND target_type = ? AND target_id = ?',
            [$user['id'], $targetType, $targetId]
        );

        if ($existing !== null) {
            $this->db->batch([
                ['sql' => 'DELETE FROM likes WHERE id = ?', 'params' => [$existing['id']]],
                ['sql' => 'UPDATE ' . $table . ' SET likes_count = MAX(0, likes_count - 1) WHERE id = ?', 'params' => [$targetId]],
            ]);
            Response::success(['liked' => false]);
        }

        $now = TursoClient::now();
        $stmts = [
            [
                'sql' => 'INSERT INTO likes (id, user_id, target_type, target_id, created_at) VALUES (?, ?, ?, ?, ?)',
                'params' => [TursoClient::uuid(), $user['id'], $targetType, $targetId, $now],
            ],
            [
                'sql' => 'UPDATE ' . $table . ' SET likes_count = likes_count + 1 WHERE id = ?',
                'params' => [$targetId],
            ],
        ];

        if ($target['user_id'] !== $user['id']) {
            $stmts[] = [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $target['user_id'],
                    $user['id'],
                    'like',
                    $targetType,
                    $targetId,
                    $user['display_name'] . ' liked your ' . $targetType,
                    $now,
                ],
            ];
        }

        $this->db->batch($stmts);
        Response::success(['liked' => true]);
    }

    public function toggleBookmark(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $targetType = (string)$req->input('target_type', 'post');
        $targetId = Validator::cleanString($req->input('target_id', ''), 64);

        if (!in_array($targetType, ['post', 'project'], true) || $targetId === '') {
            Response::error('Invalid target_type or target_id', 422);
        }

        $table = $targetType === 'post' ? 'posts' : 'projects';
        $target = $this->db->queryOne('SELECT id FROM ' . $table . ' WHERE id = ?', [$targetId]);
        if ($target === null) {
            Response::error('Target not found', 404);
        }

        $existing = $this->db->queryOne(
            'SELECT id FROM bookmarks WHERE user_id = ? AND target_type = ? AND target_id = ?',
            [$user['id'], $targetType, $targetId]
        );

        if ($existing !== null) {
            $this->db->batch([
                ['sql' => 'DELETE FROM bookmarks WHERE id = ?', 'params' => [$existing['id']]],
                ['sql' => 'UPDATE ' . $table . ' SET bookmarks_count = MAX(0, bookmarks_count - 1) WHERE id = ?', 'params' => [$targetId]],
            ]);
            Response::success(['bookmarked' => false]);
        }

        $this->db->batch([
            [
                'sql' => 'INSERT INTO bookmarks (id, user_id, target_type, target_id, created_at) VALUES (?, ?, ?, ?, ?)',
                'params' => [TursoClient::uuid(), $user['id'], $targetType, $targetId, TursoClient::now()],
            ],
            [
                'sql' => 'UPDATE ' . $table . ' SET bookmarks_count = bookmarks_count + 1 WHERE id = ?',
                'params' => [$targetId],
            ],
        ]);
        Response::success(['bookmarked' => true]);
    }

    public function listBookmarks(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $posts = $this->db->query(
            'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM bookmarks b JOIN posts p ON p.id = b.target_id JOIN users u ON u.id = p.user_id WHERE b.user_id = ? AND b.target_type = ? ORDER BY b.created_at DESC LIMIT 50',
            [$user['id'], 'post']
        );
        foreach ($posts as &$p) {
            $p['media_urls'] = json_decode((string)$p['media_urls'], true) ?: [];
            $p['is_bookmarked'] = true;
        }

        $projects = $this->db->query(
            'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM bookmarks b JOIN projects pr ON pr.id = b.target_id JOIN users u ON u.id = pr.user_id WHERE b.user_id = ? AND b.target_type = ? ORDER BY b.created_at DESC LIMIT 50',
            [$user['id'], 'project']
        );
        foreach ($projects as &$pr) {
            $pr['media_urls'] = json_decode((string)$pr['media_urls'], true) ?: [];
            $pr['tags'] = json_decode((string)$pr['tags'], true) ?: [];
            $pr['is_bookmarked'] = true;
        }

        Response::success([
            'posts' => $posts,
            'projects' => $projects,
        ]);
    }

    public function toggleRepost(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $postId = (string)($req->params['id'] ?? '');

        $orig = $this->db->queryOne('SELECT id, user_id FROM posts WHERE id = ?', [$postId]);
        if ($orig === null) {
            Response::error('Post not found', 404);
        }

        $existing = $this->db->queryOne(
            'SELECT id FROM posts WHERE user_id = ? AND repost_of_id = ?',
            [$user['id'], $postId]
        );

        if ($existing !== null) {
            $this->db->batch([
                ['sql' => 'DELETE FROM posts WHERE id = ?', 'params' => [$existing['id']]],
                ['sql' => 'UPDATE posts SET reposts_count = MAX(0, reposts_count - 1) WHERE id = ?', 'params' => [$postId]],
                ['sql' => 'UPDATE users SET posts_count = MAX(0, posts_count - 1) WHERE id = ?', 'params' => [$user['id']]],
            ]);
            Response::success(['reposted' => false]);
        }

        $now = TursoClient::now();
        $stmts = [
            [
                'sql' => 'INSERT INTO posts (id, user_id, repost_of_id, content, category, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?)',
                'params' => [TursoClient::uuid(), $user['id'], $postId, '', 'Repost', $now, $now],
            ],
            [
                'sql' => 'UPDATE posts SET reposts_count = reposts_count + 1 WHERE id = ?',
                'params' => [$postId],
            ],
            [
                'sql' => 'UPDATE users SET posts_count = posts_count + 1 WHERE id = ?',
                'params' => [$user['id']],
            ],
        ];

        if ($orig['user_id'] !== $user['id']) {
            $stmts[] = [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $orig['user_id'],
                    $user['id'],
                    'repost',
                    'post',
                    $postId,
                    $user['display_name'] . ' reposted your update',
                    $now,
                ],
            ];
        }

        $this->db->batch($stmts);
        Response::success(['reposted' => true]);
    }

    public function toggleFollow(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $targetId = (string)($req->params['userId'] ?? '');

        if ($targetId === $user['id']) {
            Response::error('You cannot follow yourself', 422);
        }

        $target = $this->db->queryOne('SELECT id FROM users WHERE id = ?', [$targetId]);
        if ($target === null) {
            Response::error('Creator not found', 404);
        }

        $existing = $this->db->queryOne(
            'SELECT 1 AS f FROM follows WHERE follower_id = ? AND following_id = ?',
            [$user['id'], $targetId]
        );

        if ($existing !== null) {
            $this->db->batch([
                ['sql' => 'DELETE FROM follows WHERE follower_id = ? AND following_id = ?', 'params' => [$user['id'], $targetId]],
                ['sql' => 'UPDATE users SET following_count = MAX(0, following_count - 1) WHERE id = ?', 'params' => [$user['id']]],
                ['sql' => 'UPDATE users SET followers_count = MAX(0, followers_count - 1) WHERE id = ?', 'params' => [$targetId]],
            ]);
            Response::success(['following' => false]);
        }

        $now = TursoClient::now();
        $this->db->batch([
            ['sql' => 'INSERT INTO follows (follower_id, following_id, created_at) VALUES (?, ?, ?)', 'params' => [$user['id'], $targetId, $now]],
            ['sql' => 'UPDATE users SET following_count = following_count + 1 WHERE id = ?', 'params' => [$user['id']]],
            ['sql' => 'UPDATE users SET followers_count = followers_count + 1 WHERE id = ?', 'params' => [$targetId]],
            [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $targetId,
                    $user['id'],
                    'follow',
                    'user',
                    $user['id'],
                    $user['display_name'] . ' started following you',
                    $now,
                ],
            ],
        ]);
        Response::success(['following' => true]);
    }
}
```

#### `htdocs/api/controllers/NotificationController.php`
```php
<?php
declare(strict_types=1);

class NotificationController
{
    public function __construct(private TursoClient $db) {}

    public function index(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $since = Validator::cleanString($req->queryParam('since', ''), 40);
        $unreadOnly = $req->queryParam('unread_only', '') === '1';

        $where = ['n.user_id = ?'];
        $params = [$user['id']];

        if ($since !== '') {
            $where[] = 'n.created_at > ?';
            $params[] = $since;
        }
        if ($unreadOnly) {
            $where[] = 'n.is_read = 0';
        }

        $sql = 'SELECT n.*, u.username AS actor_username, u.display_name AS actor_name, u.avatar_url AS actor_avatar, u.is_verified AS actor_verified FROM notifications n LEFT JOIN users u ON u.id = n.actor_id WHERE ' . implode(' AND ', $where) . ' ORDER BY n.created_at DESC LIMIT 60';
        $items = $this->db->query($sql, $params);
        $unread = $this->db->queryOne(
            'SELECT COUNT(*) AS cnt FROM notifications WHERE user_id = ? AND is_read = 0',
            [$user['id']]
        );

        Response::success([
            'notifications' => $items,
            'unread_count' => (int)($unread['cnt'] ?? 0),
        ]);
    }

    public function markRead(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $id = (string)($req->params['id'] ?? '');

        $this->db->execute(
            'UPDATE notifications SET is_read = 1 WHERE id = ? AND user_id = ?',
            [$id, $user['id']]
        );
        Response::success(['read' => true]);
    }

    public function markAllRead(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $this->db->execute('UPDATE notifications SET is_read = 1 WHERE user_id = ? AND is_read = 0', [$user['id']]);
        Response::success(['all_read' => true]);
    }

    public function stream(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        while (ob_get_level() > 0) {
            ob_end_clean();
        }
        ignore_user_abort(false);
        set_time_limit(30);

        header('Content-Type: text/event-stream; charset=utf-8');
        header('Cache-Control: no-cache, no-store, must-revalidate');
        header('Connection: keep-alive');
        header('X-Accel-Buffering: no');

        echo "retry: 3000\n\n";
        flush();

        $lastCheck = Validator::cleanString($req->queryParam('since', TursoClient::now()), 40);
        $deadline = time() + 20;

        while (time() < $deadline) {
            if (connection_aborted() === 1) {
                break;
            }

            $rows = $this->db->query(
                'SELECT n.*, u.username AS actor_username, u.display_name AS actor_name, u.avatar_url AS actor_avatar, u.is_verified AS actor_verified FROM notifications n LEFT JOIN users u ON u.id = n.actor_id WHERE n.user_id = ? AND n.created_at > ? ORDER BY n.created_at ASC LIMIT 20',
                [$user['id'], $lastCheck]
            );

            if (!empty($rows)) {
                foreach ($rows as $row) {
                    $lastCheck = (string)$row['created_at'];
                    echo "event: notification\n";
                    echo 'id: ' . $row['id'] . "\n";
                    echo 'data: ' . json_encode($row, JSON_UNESCAPED_SLASHES) . "\n\n";
                }
                flush();
            } else {
                echo "event: heartbeat\n";
                echo 'data: ' . json_encode(['ts' => TursoClient::now()]) . "\n\n";
                flush();
            }

            usleep(2500000);
        }

        exit;
    }
}
```

#### `htdocs/api/controllers/VerificationController.php`
```php
<?php
declare(strict_types=1);

class VerificationController
{
    public function __construct(private TursoClient $db) {}

    public function submit(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $tier = in_array($req->input('tier'), ['creator', 'notable', 'studio'], true) ? (string)$req->input('tier') : 'creator';
        $portfolioUrl = Validator::cleanString($req->input('portfolio_url', $user['website_url']), 300);
        $discipline = Validator::cleanString($req->input('discipline', $user['creator_role']), 40);
        $notes = Validator::cleanString($req->input('notes', ''), 600);

        if ($portfolioUrl === '' || !Validator::isValidUrl($portfolioUrl)) {
            Response::error('Valid portfolio URL is required for creator verification', 422);
        }

        $pending = $this->db->queryOne(
            'SELECT id FROM verification_requests WHERE user_id = ? AND status = ?',
            [$user['id'], 'pending']
        );
        if ($pending !== null) {
            Response::error('You already have a verification request under review', 409);
        }

        $id = TursoClient::uuid();
        $now = TursoClient::now();

        $this->db->execute(
            'INSERT INTO verification_requests (id, user_id, tier, portfolio_url, discipline, notes, status, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)',
            [$id, $user['id'], $tier, $portfolioUrl, $discipline, $notes, 'pending', $now, $now]
        );

        Response::success(['request_id' => $id, 'status' => 'pending'], 201);
    }

    public function status(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $latest = $this->db->queryOne(
            'SELECT * FROM verification_requests WHERE user_id = ? ORDER BY created_at DESC LIMIT 1',
            [$user['id']]
        );
        Response::success([
            'is_verified' => (bool)$user['is_verified'],
            'verification_tier' => $user['verification_tier'],
            'latest_request' => $latest,
        ]);
    }

    public function review(Request $req): void
    {
        $admin = AuthMiddleware::requireAdmin($req);
        $id = (string)($req->params['id'] ?? '');
        $decision = (string)$req->input('decision', '');

        if (!in_array($decision, ['approved', 'rejected'], true)) {
            Response::error('Decision must be approved or rejected', 422);
        }

        $vr = $this->db->queryOne('SELECT * FROM verification_requests WHERE id = ?', [$id]);
        if ($vr === null) {
            Response::error('Verification request not found', 404);
        }

        $now = TursoClient::now();
        $stmts = [
            [
                'sql' => 'UPDATE verification_requests SET status = ?, reviewed_by = ?, updated_at = ? WHERE id = ?',
                'params' => [$decision, $admin['id'], $now, $id],
            ],
        ];

        if ($decision === 'approved') {
            $stmts[] = [
                'sql' => 'UPDATE users SET is_verified = 1, verification_tier = ?, updated_at = ? WHERE id = ?',
                'params' => [$vr['tier'], $now, $vr['user_id']],
            ];
            $stmts[] = [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $vr['user_id'],
                    $admin['id'],
                    'verification',
                    'user',
                    $vr['user_id'],
                    'Your creator account is now verified (' . $vr['tier'] . ')',
                    $now,
                ],
            ];
        } else {
            $stmts[] = [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $vr['user_id'],
                    $admin['id'],
                    'verification',
                    'user',
                    $vr['user_id'],
                    'Your verification request was not approved at this time',
                    $now,
                ],
            ];
        }

        $this->db->batch($stmts);
        Response::success(['status' => $decision]);
    }
}
```

#### `htdocs/api/controllers/DashboardController.php`
```php
<?php
declare(strict_types=1);

class DashboardController
{
    public function __construct(private TursoClient $db) {}

    public function overview(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $projectStats = $this->db->queryOne(
            'SELECT COUNT(*) AS total_projects, COALESCE(SUM(views_count), 0) AS project_views, COALESCE(SUM(likes_count), 0) AS project_likes, COALESCE(SUM(bookmarks_count), 0) AS project_bookmarks FROM projects WHERE user_id = ?',
            [$user['id']]
        );

        $postStats = $this->db->queryOne(
            'SELECT COUNT(*) AS total_posts, COALESCE(SUM(views_count), 0) AS post_views, COALESCE(SUM(likes_count), 0) AS post_likes, COALESCE(SUM(reposts_count), 0) AS post_reposts, COALESCE(SUM(replies_count), 0) AS post_replies FROM posts WHERE user_id = ? AND repost_of_id IS NULL',
            [$user['id']]
        );

        $myProjects = $this->db->query(
            'SELECT id, title, slug, discipline, cover_url, status, views_count, likes_count, bookmarks_count, comments_count, created_at FROM projects WHERE user_id = ? ORDER BY updated_at DESC LIMIT 20',
            [$user['id']]
        );

        $recentEngagement = $this->db->query(
            'SELECT n.id, n.type, n.message, n.created_at, u.username AS actor_username, u.display_name AS actor_name, u.avatar_url AS actor_avatar FROM notifications n LEFT JOIN users u ON u.id = n.actor_id WHERE n.user_id = ? ORDER BY n.created_at DESC LIMIT 12',
            [$user['id']]
        );

        Response::success([
            'metrics' => [
                'followers_count' => (int)$user['followers_count'],
                'following_count' => (int)$user['following_count'],
                'total_projects' => (int)($projectStats['total_projects'] ?? 0),
                'project_views' => (int)($projectStats['project_views'] ?? 0),
                'project_likes' => (int)($projectStats['project_likes'] ?? 0),
                'project_bookmarks' => (int)($projectStats['project_bookmarks'] ?? 0),
                'total_posts' => (int)($postStats['total_posts'] ?? 0),
                'post_views' => (int)($postStats['post_views'] ?? 0),
                'post_likes' => (int)($postStats['post_likes'] ?? 0),
                'post_reposts' => (int)($postStats['post_reposts'] ?? 0),
            ],
            'projects' => $myProjects,
            'recent_engagement' => $recentEngagement,
        ]);
    }
}
```

#### `htdocs/api/controllers/ExploreController.php`
```php
<?php
declare(strict_types=1);

class ExploreController
{
    public function __construct(private TursoClient $db) {}

    public function index(Request $req): void
    {
        $q = Validator::cleanString($req->queryParam('q', ''), 80);
        $discipline = Validator::cleanString($req->queryParam('discipline', ''), 40);

        $like = '%' . $q . '%';

        $creatorsSql = 'SELECT id, username, display_name, bio, creator_role, avatar_url, is_verified, verification_tier, followers_count FROM users WHERE 1=1';
        $creatorsParams = [];
        if ($q !== '') {
            $creatorsSql .= ' AND (username LIKE ? OR display_name LIKE ? OR creator_role LIKE ? OR bio LIKE ?)';
            array_push($creatorsParams, $like, $like, $like, $like);
        }
        if ($discipline !== '' && strtolower($discipline) !== 'all') {
            $creatorsSql .= ' AND creator_role = ?';
            $creatorsParams[] = $discipline;
        }
        $creatorsSql .= ' ORDER BY is_verified DESC, followers_count DESC LIMIT 12';
        $creators = $this->db->query($creatorsSql, $creatorsParams);

        $projectsSql = 'SELECT pr.*, u.username, u.display_name, u.avatar_url, u.is_verified, u.verification_tier FROM projects pr JOIN users u ON u.id = pr.user_id WHERE pr.status = ?';
        $projectsParams = ['published'];
        if ($q !== '') {
            $projectsSql .= ' AND (pr.title LIKE ? OR pr.summary LIKE ? OR pr.tags LIKE ?)';
            array_push($projectsParams, $like, $like, $like);
        }
        if ($discipline !== '' && strtolower($discipline) !== 'all') {
            $projectsSql .= ' AND pr.discipline = ?';
            $projectsParams[] = $discipline;
        }
        $projectsSql .= ' ORDER BY pr.likes_count DESC, pr.views_count DESC LIMIT 12';
        $projects = $this->db->query($projectsSql, $projectsParams);
        foreach ($projects as &$pr) {
            $pr['media_urls'] = json_decode((string)$pr['media_urls'], true) ?: [];
            $pr['tags'] = json_decode((string)$pr['tags'], true) ?: [];
        }

        $postsSql = 'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.is_verified, u.verification_tier FROM posts p JOIN users u ON u.id = p.user_id WHERE p.parent_id IS NULL AND p.repost_of_id IS NULL';
        $postsParams = [];
        if ($q !== '') {
            $postsSql .= ' AND (p.content LIKE ? OR p.category LIKE ?)';
            array_push($postsParams, $like, $like);
        }
        $postsSql .= ' ORDER BY p.likes_count DESC, p.created_at DESC LIMIT 15';
        $posts = $this->db->query($postsSql, $postsParams);
        foreach ($posts as &$p) {
            $p['media_urls'] = json_decode((string)$p['media_urls'], true) ?: [];
        }

        $disciplines = $this->db->query(
            'SELECT discipline, COUNT(*) AS count FROM projects WHERE status = ? GROUP BY discipline ORDER BY count DESC LIMIT 10',
            ['published']
        );

        Response::success([
            'creators' => $creators,
            'projects' => $projects,
            'posts' => $posts,
            'disciplines' => $disciplines,
        ]);
    }
}
```

#### `htdocs/api/controllers/UploadController.php`
```php
<?php
declare(strict_types=1);

class UploadController
{
    public function __construct(private array $config) {}

    public function upload(Request $req): void
    {
        AuthMiddleware::requireAuth($req);

        if (empty($_FILES['file']) || !is_array($_FILES['file'])) {
            Response::error('No file uploaded', 422);
        }

        $file = $_FILES['file'];
        if (($file['error'] ?? UPLOAD_ERR_NO_FILE) !== UPLOAD_ERR_OK) {
            Response::error('Upload failed with error code ' . ($file['error'] ?? 'unknown'), 400);
        }

        $maxBytes = (int)$this->config['uploads']['max_bytes'];
        if ((int)$file['size'] > $maxBytes || (int)$file['size'] <= 0) {
            Response::error('File size must be between 1 byte and ' . round($maxBytes / 1048576, 1) . ' MB', 422);
        }

        $finfo = new finfo(FILEINFO_MIME_TYPE);
        $mime = (string)$finfo->file($file['tmp_name']);
        $allowed = [
            'image/jpeg' => 'jpg',
            'image/png' => 'png',
            'image/webp' => 'webp',
            'image/gif' => 'gif',
        ];

        if (!isset($allowed[$mime])) {
            Response::error('Only JPG, PNG, WEBP, and GIF images are allowed', 422);
        }

        $subDir = gmdate('Ym');
        $targetDir = rtrim($this->config['uploads']['dir'], '/') . '/' . $subDir;
        if (!is_dir($targetDir) && !mkdir($targetDir, 0755, true) && !is_dir($targetDir)) {
            Response::error('Failed to prepare upload directory', 500);
        }

        $filename = bin2hex(random_bytes(16)) . '.' . $allowed[$mime];
        $destPath = $targetDir . '/' . $filename;

        if (!move_uploaded_file($file['tmp_name'], $destPath)) {
            Response::error('Failed to save uploaded file', 500);
        }

        $url = rtrim($this->config['uploads']['base_url'], '/') . '/' . $subDir . '/' . $filename;
        Response::success(['url' => $url, 'mime' => $mime], 201);
    }
}
```

---

### 5. API Front Controller & Route Map (`htdocs/api/index.php`)

```php
<?php
declare(strict_types=1);

$config = require __DIR__ . '/config/config.php';

header('Access-Control-Allow-Origin: ' . ($config['cors_origin'] ?? '*'));
header('Access-Control-Allow-Headers: Content-Type, Authorization, X-Auth-Token');
header('Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS');

if (strtoupper($_SERVER['REQUEST_METHOD'] ?? 'GET') === 'OPTIONS') {
    http_response_code(204);
    exit;
}

require_once __DIR__ . '/core/TursoClient.php';
require_once __DIR__ . '/core/JwtService.php';
require_once __DIR__ . '/core/Request.php';
require_once __DIR__ . '/core/Response.php';
require_once __DIR__ . '/core/Validator.php';
require_once __DIR__ . '/core/AuthMiddleware.php';
require_once __DIR__ . '/core/Router.php';

require_once __DIR__ . '/controllers/AuthController.php';
require_once __DIR__ . '/controllers/OAuthController.php';
require_once __DIR__ . '/controllers/UserController.php';
require_once __DIR__ . '/controllers/PostController.php';
require_once __DIR__ . '/controllers/ProjectController.php';
require_once __DIR__ . '/controllers/InteractionController.php';
require_once __DIR__ . '/controllers/NotificationController.php';
require_once __DIR__ . '/controllers/VerificationController.php';
require_once __DIR__ . '/controllers/DashboardController.php';
require_once __DIR__ . '/controllers/ExploreController.php';
require_once __DIR__ . '/controllers/UploadController.php';

set_exception_handler(static function (Throwable $e): void {
    $code = $e->getCode();
    $status = is_int($code) && $code >= 400 && $code < 600 ? $code : 500;
    Response::error($e->getMessage() ?: 'Internal server error', $status);
});

$db = new TursoClient($config['turso']['url'], $config['turso']['auth_token']);
$jwt = new JwtService(
    $config['jwt']['secret'],
    $config['jwt']['issuer'],
    (int)$config['jwt']['access_ttl']
);

$request = new Request();
AuthMiddleware::attachOptional($request, $jwt, $db);

$authCtrl = new AuthController($db, $jwt, $config);
$oauthCtrl = new OAuthController($db, $authCtrl, $config);
$userCtrl = new UserController($db);
$postCtrl = new PostController($db);
$projectCtrl = new ProjectController($db);
$interactionCtrl = new InteractionController($db);
$notificationCtrl = new NotificationController($db);
$verificationCtrl = new VerificationController($db);
$dashboardCtrl = new DashboardController($db);
$exploreCtrl = new ExploreController($db);
$uploadCtrl = new UploadController($config);

$router = new Router();

$router->add('GET', '/health', static fn() => Response::success(['status' => 'healthy', 'service' => 'flinch-api']));

$router->add('POST', '/auth/register', [$authCtrl, 'register']);
$router->add('POST', '/auth/login', [$authCtrl, 'login']);
$router->add('POST', '/auth/refresh', [$authCtrl, 'refresh']);
$router->add('POST', '/auth/logout', [$authCtrl, 'logout']);
$router->add('GET', '/auth/me', [$authCtrl, 'me']);
$router->add('POST', '/auth/password', [$authCtrl, 'changePassword']);

$router->add('GET', '/oauth/{provider}/redirect', [$oauthCtrl, 'redirect']);
$router->add('GET', '/oauth/{provider}/callback', [$oauthCtrl, 'callback']);
$router->add('POST', '/oauth/{provider}/unlink', [$oauthCtrl, 'unlink']);

$router->add('GET', '/creators', [$userCtrl, 'listCreators']);
$router->add('PATCH', '/creators/me', [$userCtrl, 'updateProfile']);
$router->add('GET', '/creators/{username}', [$userCtrl, 'profile']);
$router->add('GET', '/creators/{username}/followers', [$userCtrl, 'followers']);
$router->add('GET', '/creators/{username}/following', [$userCtrl, 'following']);

$router->add('GET', '/posts', [$postCtrl, 'feed']);
$router->add('POST', '/posts', [$postCtrl, 'create']);
$router->add('GET', '/posts/{id}', [$postCtrl, 'show']);
$router->add('DELETE', '/posts/{id}', [$postCtrl, 'delete']);

$router->add('GET', '/projects', [$projectCtrl, 'index']);
$router->add('POST', '/projects', [$projectCtrl, 'create']);
$router->add('GET', '/projects/{slug}', [$projectCtrl, 'show']);
$router->add('PATCH', '/projects/{id}', [$projectCtrl, 'update']);
$router->add('DELETE', '/projects/{id}', [$projectCtrl, 'delete']);
$router->add('POST', '/projects/{id}/comments', [$projectCtrl, 'addComment']);

$router->add('POST', '/interactions/like', [$interactionCtrl, 'toggleLike']);
$router->add('POST', '/interactions/bookmark', [$interactionCtrl, 'toggleBookmark']);
$router->add('GET', '/interactions/bookmarks', [$interactionCtrl, 'listBookmarks']);
$router->add('POST', '/interactions/repost/{id}', [$interactionCtrl, 'toggleRepost']);
$router->add('POST', '/interactions/follow/{userId}', [$interactionCtrl, 'toggleFollow']);

$router->add('GET', '/notifications', [$notificationCtrl, 'index']);
$router->add('GET', '/notifications/stream', [$notificationCtrl, 'stream']);
$router->add('POST', '/notifications/read-all', [$notificationCtrl, 'markAllRead']);
$router->add('PATCH', '/notifications/{id}/read', [$notificationCtrl, 'markRead']);

$router->add('POST', '/verification/request', [$verificationCtrl, 'submit']);
$router->add('GET', '/verification/status', [$verificationCtrl, 'status']);
$router->add('POST', '/verification/{id}/review', [$verificationCtrl, 'review']);

$router->add('GET', '/dashboard/overview', [$dashboardCtrl, 'overview']);
$router->add('GET', '/explore', [$exploreCtrl, 'index']);
$router->add('POST', '/uploads', [$uploadCtrl, 'upload']);

$router->dispatch($request);
```

---

### 6. API Endpoints Summary

| Domain | Method & Endpoint | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST /api/auth/register` | Public | Register creator + issue JWT & refresh token |
| **Auth** | `POST /api/auth/login` | Public | Login via username/email + issue JWT |
| **Auth** | `POST /api/auth/refresh` | Public | Rotate refresh token & issue new access JWT |
| **Auth** | `POST /api/auth/logout` | Public | Revoke refresh token |
| **Auth** | `GET /api/auth/me` | JWT | Current user profile, linked OAuth, unread count |
| **Auth** | `POST /api/auth/password` | JWT | Update password & revoke old refresh tokens |
| **OAuth** | `GET /api/oauth/{provider}/redirect` | Optional | Start GitHub, X, TikTok, Google, Facebook OAuth |
| **OAuth** | `GET /api/oauth/{provider}/callback` | Public | Exchange code, upsert user, redirect with JWT |
| **OAuth** | `POST /api/oauth/{provider}/unlink` | JWT | Unlink OAuth provider |
| **Creators** | `GET /api/creators` | Optional | Directory filtered by role, verified, search |
| **Creators** | `GET /api/creators/{username}` | Optional | Creator profile + follow state |
| **Creators** | `PATCH /api/creators/me` | JWT | Update profile, role, avatar, banner, links |
| **Posts** | `GET /api/posts` | Optional | For-You / Following / Creator / Category feed |
| **Posts** | `POST /api/posts` | JWT | Publish update, reply, media, or linked project |
| **Posts** | `GET /api/posts/{id}` | Optional | Thread view with replies & view increment |
| **Posts** | `DELETE /api/posts/{id}` | JWT | Delete own post |
| **Projects** | `GET /api/projects` | Optional | Portfolio projects filtered by discipline/tags |
| **Projects** | `POST /api/projects` | JWT | Publish or draft a portfolio project |
| **Projects** | `GET /api/projects/{slug}` | Optional | Showcase details & project comments |
| **Projects** | `PATCH /api/projects/{id}` | JWT | Edit project / toggle draft or published |
| **Projects** | `DELETE /api/projects/{id}` | JWT | Remove project |
| **Projects** | `POST /api/projects/{id}/comments` | JWT | Comment on a portfolio project |
| **Engage** | `POST /api/interactions/like` | JWT | Toggle like on post or project |
| **Engage** | `POST /api/interactions/bookmark` | JWT | Toggle bookmark on post or project |
| **Engage** | `GET /api/interactions/bookmarks` | JWT | Retrieve saved posts & projects |
| **Engage** | `POST /api/interactions/repost/{id}` | JWT | Toggle repost on an update |
| **Engage** | `POST /api/interactions/follow/{userId}` | JWT | Follow / unfollow a creator |
| **Notify** | `GET /api/notifications` | JWT | Fetch notifications & delta updates (`?since=`) |
| **Notify** | `GET /api/notifications/stream` | JWT | Real-time SSE notification stream |
| **Notify** | `PATCH /api/notifications/{id}/read` | JWT | Mark single notification read |
| **Notify** | `POST /api/notifications/read-all` | JWT | Mark all notifications read |
| **Verify** | `POST /api/verification/request` | JWT | Apply for creator/notable/studio badge |
| **Verify** | `GET /api/verification/status` | JWT | Check verification status |
| **Verify** | `POST /api/verification/{id}/review` | Admin | Approve or reject verification request |
| **Studio** | `GET /api/dashboard/overview` | JWT | Minimalist creator metrics & project management |
| **Explore** | `GET /api/explore` | Optional | Cross-platform search & trending disciplines |
| **Media** | `POST /api/uploads` | JWT | Upload validated JPG/PNG/WEBP/GIF image |

---

### 7. Static Creator Frontend (`htdocs/index.html` & `htdocs/assets/js/app.js`)

#### `htdocs/index.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flinch — Where Creators Showcase & Connect</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300..800;1,9..40,400&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"DM Sans"', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        flinch: {
                            50: '#eef6ff',
                            500: '#1d9bf0',
                            600: '#1a8cd8',
                        }
                    }
                }
            }
        };
    </script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased selection:bg-flinch-500 selection:text-white">
    <div id="app" class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <aside class="w-20 xl:w-64 sticky top-0 h-screen border-r border-zinc-200 dark:border-zinc-800 px-3 xl:px-5 py-4 flex flex-col justify-between">
            <div class="space-y-2">
                <button onclick="FlinchApp.navigate('home')" class="flex items-center gap-3 px-3 py-2.5 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition">
                    <div class="w-8 h-8 rounded-lg bg-zinc-900 dark:bg-white text-white dark:text-black flex items-center justify-center font-bold text-lg">F</div>
                    <span class="hidden xl:inline font-bold text-xl tracking-tight">Flinch</span>
                </button>

                <nav class="space-y-1 pt-2" id="main-nav">
                    <button data-nav="home" onclick="FlinchApp.navigate('home')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-house text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Feed</span>
                    </button>
                    <button data-nav="explore" onclick="FlinchApp.navigate('explore')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-compass text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Explore</span>
                    </button>
                    <button data-nav="projects" onclick="FlinchApp.navigate('projects')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-squares-four text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Showcase</span>
                    </button>
                    <button data-nav="notifications" onclick="FlinchApp.navigate('notifications')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left relative">
                        <i class="ph ph-bell text-2xl"></i>
                        <span id="notif-badge" class="hidden absolute left-7 top-2.5 bg-flinch-500 text-white text-[10px] font-bold px-1.5 py-0.5 rounded-full">0</span>
                        <span class="hidden xl:inline text-[17px]">Notifications</span>
                    </button>
                    <button data-nav="bookmarks" onclick="FlinchApp.navigate('bookmarks')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-bookmark-simple text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Bookmarks</span>
                    </button>
                    <button data-nav="dashboard" onclick="FlinchApp.navigate('dashboard')" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-chart-line-up text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Studio</span>
                    </button>
                    <button data-nav="profile" onclick="FlinchApp.openMyProfile()" class="nav-btn w-full flex items-center gap-4 px-3.5 py-3 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-left">
                        <i class="ph ph-user text-2xl"></i>
                        <span class="hidden xl:inline text-[17px]">Profile</span>
                    </button>
                </nav>

                <button onclick="FlinchApp.openProjectModal()" class="mt-4 w-full bg-flinch-500 hover:bg-flinch-600 text-white font-semibold py-3 px-4 rounded-full flex items-center justify-center gap-2 transition shadow-sm">
                    <i class="ph ph-plus-circle text-xl"></i>
                    <span class="hidden xl:inline">New Project</span>
                </button>
            </div>

            <div class="space-y-3">
                <button onclick="FlinchApp.toggleTheme()" class="w-full flex items-center gap-4 px-3.5 py-2.5 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-zinc-600 dark:text-zinc-400">
                    <i id="theme-icon" class="ph ph-sun text-xl"></i>
                    <span class="hidden xl:inline text-sm font-medium">Switch Theme</span>
                </button>
                <div id="sidebar-user"></div>
            </div>
        </aside>

        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div id="main-content"></div>
        </main>

        <aside class="hidden lg:block w-80 xl:w-96 px-6 py-4 sticky top-0 h-screen overflow-y-auto space-y-5">
            <div class="relative">
                <i class="ph ph-magnifying-glass absolute left-4 top-3.5 text-zinc-400"></i>
                <input id="global-search" type="text" placeholder="Search creators, projects..." onkeydown="if(event.key==='Enter') FlinchApp.runSearch(this.value)" class="w-full bg-zinc-100 dark:bg-zinc-900 rounded-full pl-11 pr-4 py-2.5 text-sm outline-none focus:ring-2 focus:ring-flinch-500">
            </div>

            <div id="auth-sidebar-card"></div>

            <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4">
                <h3 class="font-bold text-base mb-3">Rising Creators</h3>
                <div id="rising-creators" class="space-y-3 text-sm text-zinc-500">Loading creators...</div>
            </div>

            <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4">
                <h3 class="font-bold text-base mb-3">Creator Disciplines</h3>
                <div class="flex flex-wrap gap-2">
                    <button onclick="FlinchApp.filterDiscipline('Designer')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Designer</button>
                    <button onclick="FlinchApp.filterDiscipline('Artist')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Artist</button>
                    <button onclick="FlinchApp.filterDiscipline('Actor')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Actor</button>
                    <button onclick="FlinchApp.filterDiscipline('Filmmaker')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Filmmaker</button>
                    <button onclick="FlinchApp.filterDiscipline('3D Creator')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">3D Creator</button>
                    <button onclick="FlinchApp.filterDiscipline('Photographer')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Photographer</button>
                    <button onclick="FlinchApp.filterDiscipline('Musician')" class="px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-900 hover:bg-flinch-500 hover:text-white transition">Musician</button>
                </div>
            </div>
        </aside>
    </div>

    <div id="modal-root" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4"></div>
    <div id="toast-root" class="fixed bottom-5 right-5 z-50 space-y-2"></div>

    <script src="/assets/js/app.js"></script>
</body>
</html>
```

#### `htdocs/assets/js/app.js`
```javascript
const FlinchApp = (() => {
    const API_BASE = '/api';

    const state = {
        user: null,
        accessToken: localStorage.getItem('flinch_access_token') || '',
        refreshToken: localStorage.getItem('flinch_refresh_token') || '',
        view: 'home',
        feedTab: 'for-you',
        discipline: '',
        searchQuery: '',
        profileUsername: '',
        unreadCount: 0,
        sseSource: null,
        pollTimer: null,
        lastNotifTs: new Date().toISOString(),
    };

    function initTheme() {
        const saved = localStorage.getItem('flinch_theme') || 'dark';
        document.documentElement.classList.toggle('dark', saved === 'dark');
        updateThemeIcon(saved);
    }

    function toggleTheme() {
        const isDark = document.documentElement.classList.toggle('dark');
        const next = isDark ? 'dark' : 'light';
        localStorage.setItem('flinch_theme', next);
        updateThemeIcon(next);
    }

    function updateThemeIcon(theme) {
        const icon = document.getElementById('theme-icon');
        if (icon) {
            icon.className = theme === 'dark' ? 'ph ph-sun text-xl' : 'ph ph-moon text-xl';
        }
    }

    function toast(msg, isError = false) {
        const root = document.getElementById('toast-root');
        const el = document.createElement('div');
        el.className = `px-4 py-2.5 rounded-xl text-sm font-medium shadow-lg transition ${isError ? 'bg-red-600 text-white' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}`;
        el.textContent = msg;
        root.appendChild(el);
        setTimeout(() => el.remove(), 3500);
    }

    function escapeHtml(str) {
        return String(str ?? '')
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    function verifiedBadge(isVerified, tier) {
        if (!isVerified) return '';
        const color = tier === 'studio' ? 'text-amber-500' : tier === 'notable' ? 'text-purple-500' : 'text-flinch-500';
        return `<i class="ph-fill ph-seal-check ${color} text-base inline-block align-middle ml-1" title="Verified ${escapeHtml(tier || 'creator')}"></i>`;
    }

    function avatarHtml(url, name, size = 'w-10 h-10') {
        if (url) {
            return `<img src="${escapeHtml(url)}" alt="${escapeHtml(name)}" class="${size} rounded-full object-cover bg-zinc-200 dark:bg-zinc-800 shrink-0">`;
        }
        const initial = escapeHtml((name || 'C').charAt(0).toUpperCase());
        return `<div class="${size} rounded-full bg-flinch-500/20 text-flinch-500 font-bold flex items-center justify-center shrink-0">${initial}</div>`;
    }

    async function api(path, options = {}, retry = true) {
        const headers = options.headers ? { ...options.headers } : {};
        if (!(options.body instanceof FormData) && !headers['Content-Type']) {
            headers['Content-Type'] = 'application/json';
        }
        if (state.accessToken) {
            headers['Authorization'] = `Bearer ${state.accessToken}`;
        }

        const res = await fetch(`${API_BASE}${path}`, { ...options, headers });
        const data = await res.json().catch(() => ({ ok: false, error: 'Invalid JSON response' }));

        if (res.status === 401 && retry && state.refreshToken) {
            const refreshed = await attemptRefresh();
            if (refreshed) {
                return api(path, options, false);
            }
        }

        if (!res.ok || !data.ok) {
            throw new Error(data.error || `Request failed (${res.status})`);
        }
        return data.data;
    }

    async function attemptRefresh() {
        try {
            const res = await fetch(`${API_BASE}/auth/refresh`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ refresh_token: state.refreshToken }),
            });
            const data = await res.json();
            if (res.ok && data.ok && data.data) {
                setTokens(data.data.access_token, data.data.refresh_token);
                state.user = data.data.user;
                return true;
            }
        } catch (e) {
        }
        clearSession();
        return false;
    }

    function setTokens(access, refresh) {
        state.accessToken = access || '';
        state.refreshToken = refresh || '';
        localStorage.setItem('flinch_access_token', state.accessToken);
        localStorage.setItem('flinch_refresh_token', state.refreshToken);
    }

    function clearSession() {
        state.user = null;
        state.accessToken = '';
        state.refreshToken = '';
        localStorage.removeItem('flinch_access_token');
        localStorage.removeItem('flinch_refresh_token');
        stopNotificationStream();
        renderSidebarUser();
    }

    function parseOAuthCallbackHash() {
        const hash = window.location.hash || '';
        if (hash.startsWith('#oauth=')) {
            const params = new URLSearchParams(hash.slice(7));
            const access = params.get('access_token');
            const refresh = params.get('refresh_token');
            if (access && refresh) {
                setTokens(access, refresh);
                toast(`Signed in via ${params.get('provider') || 'OAuth'}`);
            }
            history.replaceState(null, '', '/');
        } else if (hash.startsWith('#oauth_error=')) {
            toast(`OAuth error: ${decodeURIComponent(hash.slice(13))}`, true);
            history.replaceState(null, '', '/');
        }
    }

    async function loadSession() {
        if (!state.accessToken) {
            renderSidebarUser();
            return;
        }
        try {
            const data = await api('/auth/me');
            state.user = data.user;
            state.unreadCount = data.user.unread_notifications || 0;
            updateNotifBadge();
            startNotificationStream();
        } catch (e) {
            clearSession();
        }
        renderSidebarUser();
    }

    function updateNotifBadge() {
        const el = document.getElementById('notif-badge');
        if (!el) return;
        if (state.unreadCount > 0) {
            el.textContent = state.unreadCount > 99 ? '99+' : String(state.unreadCount);
            el.classList.remove('hidden');
        } else {
            el.classList.add('hidden');
        }
    }

    function startNotificationStream() {
        stopNotificationStream();
        if (!state.accessToken) return;

        if (typeof EventSource !== 'undefined') {
            const url = `${API_BASE}/notifications/stream?token=${encodeURIComponent(state.accessToken)}&since=${encodeURIComponent(state.lastNotifTs)}`;
            const es = new EventSource(url);
            es.addEventListener('notification', (ev) => {
                const n = JSON.parse(ev.data);
                state.lastNotifTs = n.created_at || state.lastNotifTs;
                state.unreadCount += 1;
                updateNotifBadge();
                toast(n.message);
            });
            es.onerror = () => {
                if (es.readyState === EventSource.CLOSED && !state.pollTimer) {
                    startPollingFallback();
                }
            };
            state.sseSource = es;
        } else {
            startPollingFallback();
        }
    }

    function startPollingFallback() {
        if (state.pollTimer) return;
        state.pollTimer = setInterval(async () => {
            if (!state.user) return;
            try {
                const data = await api(`/notifications?since=${encodeURIComponent(state.lastNotifTs)}`);
                state.unreadCount = data.unread_count || 0;
                updateNotifBadge();
                if (data.notifications && data.notifications.length > 0) {
                    state.lastNotifTs = data.notifications[0].created_at;
                    toast(data.notifications[0].message);
                }
            } catch (e) {
            }
        }, 12000);
    }

    function stopNotificationStream() {
        if (state.sseSource) {
            state.sseSource.close();
            state.sseSource = null;
        }
        if (state.pollTimer) {
            clearInterval(state.pollTimer);
            state.pollTimer = null;
        }
    }

    function renderSidebarUser() {
        const side = document.getElementById('sidebar-user');
        const authCard = document.getElementById('auth-sidebar-card');

        if (state.user) {
            side.innerHTML = `
                <div class="flex items-center justify-between gap-2 p-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900">
                    <button onclick="FlinchApp.openProfile('${escapeHtml(state.user.username)}')" class="flex items-center gap-2.5 min-w-0 text-left">
                        ${avatarHtml(state.user.avatar_url, state.user.display_name, 'w-9 h-9')}
                        <div class="hidden xl:block truncate">
                            <div class="text-sm font-bold truncate">${escapeHtml(state.user.display_name)}${verifiedBadge(state.user.is_verified, state.user.verification_tier)}</div>
                            <div class="text-xs text-zinc-500 truncate">@${escapeHtml(state.user.username)}</div>
                        </div>
                    </button>
                    <button onclick="FlinchApp.logout()" title="Sign out" class="hidden xl:inline-flex p-2 text-zinc-400 hover:text-red-500">
                        <i class="ph ph-sign-out text-lg"></i>
                    </button>
                </div>`;
            if (authCard) authCard.innerHTML = '';
        } else {
            side.innerHTML = `
                <button onclick="FlinchApp.openAuthModal()" class="w-full flex items-center justify-center gap-2 py-2.5 px-3 rounded-full border border-zinc-300 dark:border-zinc-700 hover:bg-zinc-100 dark:hover:bg-zinc-900 text-sm font-semibold">
                    <i class="ph ph-sign-in text-lg"></i>
                    <span class="hidden xl:inline">Sign in</span>
                </button>`;
            if (authCard) {
                authCard.innerHTML = `
                    <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 space-y-3">
                        <h3 class="font-bold text-base">Join Flinch Creators</h3>
                        <p class="text-xs text-zinc-500">Showcase projects, post studio updates, and connect with verified creatives.</p>
                        <button onclick="FlinchApp.openAuthModal()" class="w-full py-2.5 rounded-full bg-zinc-900 dark:bg-white text-white dark:text-black text-sm font-semibold">Sign in or Create Account</button>
                        <div class="grid grid-cols-5 gap-2 pt-1">
                            <a href="/api/oauth/github/redirect" title="GitHub" class="flex items-center justify-center py-2 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-github-logo text-lg"></i></a>
                            <a href="/api/oauth/x/redirect" title="X" class="flex items-center justify-center py-2 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-x-logo text-lg"></i></a>
                            <a href="/api/oauth/tiktok/redirect" title="TikTok" class="flex items-center justify-center py-2 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-tiktok-logo text-lg"></i></a>
                            <a href="/api/oauth/google/redirect" title="Google" class="flex items-center justify-center py-2 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-google-logo text-lg"></i></a>
                            <a href="/api/oauth/facebook/redirect" title="Facebook" class="flex items-center justify-center py-2 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-facebook-logo text-lg"></i></a>
                        </div>
                    </div>`;
            }
        }
    }

    async function loadRisingCreators() {
        const container = document.getElementById('rising-creators');
        if (!container) return;
        try {
            const data = await api('/creators?limit=4');
            if (!data.creators.length) {
                container.innerHTML = '<div class="text-xs text-zinc-500">No creators registered yet.</div>';
                return;
            }
            container.innerHTML = data.creators.map((c) => `
                <div class="flex items-center justify-between gap-2">
                    <button onclick="FlinchApp.openProfile('${escapeHtml(c.username)}')" class="flex items-center gap-2.5 min-w-0 text-left">
                        ${avatarHtml(c.avatar_url, c.display_name, 'w-9 h-9')}
                        <div class="min-w-0">
                            <div class="text-sm font-semibold truncate">${escapeHtml(c.display_name)}${verifiedBadge(c.is_verified, c.verification_tier)}</div>
                            <div class="text-xs text-zinc-500 truncate">@${escapeHtml(c.username)} · ${escapeHtml(c.creator_role)}</div>
                        </div>
                    </button>
                    <button onclick="FlinchApp.toggleFollow('${c.id}', this)" class="px-3 py-1 rounded-full text-xs font-semibold ${c.is_following ? 'border border-zinc-300 dark:border-zinc-700' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}">
                        ${c.is_following ? 'Following' : 'Follow'}
                    </button>
                </div>
            `).join('');
        } catch (e) {
            container.innerHTML = '<div class="text-xs text-zinc-500">Unable to load creators.</div>';
        }
    }

    function navigate(view) {
        state.view = view;
        document.querySelectorAll('.nav-btn').forEach((btn) => {
            const active = btn.dataset.nav === view;
            btn.classList.toggle('font-bold', active);
        });
        renderMainView();
    }

    function openMyProfile() {
        if (!state.user) {
            openAuthModal();
            return;
        }
        openProfile(state.user.username);
    }

    function openProfile(username) {
        state.profileUsername = username;
        state.view = 'profile';
        renderMainView();
    }

    function runSearch(q) {
        state.searchQuery = q.trim();
        state.view = 'explore';
        renderMainView();
    }

    function filterDiscipline(d) {
        state.discipline = d;
        state.view = 'projects';
        renderMainView();
    }

    async function renderMainView() {
        const root = document.getElementById('main-content');
        root.innerHTML = '<div class="p-8 text-center text-sm text-zinc-500">Loading...</div>';

        if (state.view === 'home') await renderHome(root);
        else if (state.view === 'projects') await renderProjects(root);
        else if (state.view === 'explore') await renderExplore(root);
        else if (state.view === 'notifications') await renderNotifications(root);
        else if (state.view === 'bookmarks') await renderBookmarks(root);
        else if (state.view === 'dashboard') await renderDashboard(root);
        else if (state.view === 'profile') await renderProfile(root);
    }

    async function renderHome(root) {
        const header = `
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 flex">
                <button onclick="FlinchApp.switchFeedTab('for-you')" class="flex-1 py-3.5 text-sm font-semibold hover:bg-zinc-100 dark:hover:bg-zinc-900 relative ${state.feedTab === 'for-you' ? 'text-zinc-900 dark:text-white' : 'text-zinc-500'}">
                    For you
                    ${state.feedTab === 'for-you' ? '<div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-14 h-1 rounded-full bg-flinch-500"></div>' : ''}
                </button>
                <button onclick="FlinchApp.switchFeedTab('following')" class="flex-1 py-3.5 text-sm font-semibold hover:bg-zinc-100 dark:hover:bg-zinc-900 relative ${state.feedTab === 'following' ? 'text-zinc-900 dark:text-white' : 'text-zinc-500'}">
                    Following
                    ${state.feedTab === 'following' ? '<div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-16 h-1 rounded-full bg-flinch-500"></div>' : ''}
                </button>
            </div>`;

        const composer = state.user ? `
            <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 flex gap-3">
                ${avatarHtml(state.user.avatar_url, state.user.display_name)}
                <div class="flex-1 space-y-3">
                    <textarea id="composer-content" rows="2" placeholder="Share a studio update, work in progress, or casting call..." class="w-full bg-transparent text-base outline-none resize-none placeholder:text-zinc-500"></textarea>
                    <div id="composer-media-preview" class="flex gap-2 flex-wrap"></div>
                    <div class="flex items-center justify-between pt-2 border-t border-zinc-100 dark:border-zinc-900">
                        <div class="flex items-center gap-2">
                            <label class="cursor-pointer p-2 rounded-full hover:bg-flinch-500/10 text-flinch-500">
                                <i class="ph ph-image text-xl"></i>
                                <input type="file" accept="image/*" class="hidden" onchange="FlinchApp.uploadComposerImage(this)">
                            </label>
                            <select id="composer-category" class="bg-zinc-100 dark:bg-zinc-900 text-xs rounded-full px-3 py-1.5 outline-none">
                                <option value="Update">Update</option>
                                <option value="WIP">Work in Progress</option>
                                <option value="Launch">Launch</option>
                                <option value="Collab">Collab Call</option>
                            </select>
                        </div>
                        <button onclick="FlinchApp.submitPost()" class="px-5 py-1.5 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white text-sm font-semibold">Post</button>
                    </div>
                </div>
            </div>` : '';

        try {
            const tabParam = state.feedTab === 'following' && !state.user ? 'for-you' : state.feedTab;
            const data = await api(`/posts?tab=${tabParam}`);
            const feedHtml = data.posts.length
                ? data.posts.map(renderPostCard).join('')
                : '<div class="p-10 text-center text-sm text-zinc-500">No updates yet. Be the first creator to post!</div>';
            root.innerHTML = header + composer + feedHtml;
        } catch (e) {
            root.innerHTML = header + composer + `<div class="p-8 text-center text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    function switchFeedTab(tab) {
        if (tab === 'following' && !state.user) {
            openAuthModal();
            return;
        }
        state.feedTab = tab;
        renderMainView();
    }

    let composerMedia = [];

    async function uploadComposerImage(input) {
        if (!input.files || !input.files[0]) return;
        const form = new FormData();
        form.append('file', input.files[0]);
        try {
            const res = await api('/uploads', { method: 'POST', body: form });
            composerMedia.push(res.url);
            const preview = document.getElementById('composer-media-preview');
            if (preview) {
                preview.innerHTML = composerMedia.map((u) => `<img src="${escapeHtml(u)}" class="h-24 rounded-xl object-cover border border-zinc-200 dark:border-zinc-800">`).join('');
            }
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function submitPost(parentId = null) {
        const el = document.getElementById(parentId ? 'reply-content' : 'composer-content');
        const category = document.getElementById('composer-category')?.value || 'Update';
        const content = (el?.value || '').trim();
        if (!content && composerMedia.length === 0) return;

        try {
            await api('/posts', {
                method: 'POST',
                body: JSON.stringify({ content, category, media_urls: composerMedia, parent_id: parentId }),
            });
            composerMedia = [];
            toast('Update published');
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    function renderPostCard(p) {
        const item = p.repost_of ? p.repost_of : p;
        const repostBanner = p.repost_of
            ? `<div class="text-xs text-zinc-500 flex items-center gap-1.5 mb-1.5"><i class="ph ph-repeat"></i> ${escapeHtml(p.display_name)} reposted</div>`
            : '';

        const mediaHtml = (item.media_urls || []).length
            ? `<div class="grid ${item.media_urls.length > 1 ? 'grid-cols-2' : 'grid-cols-1'} gap-2 mt-2.5">${item.media_urls.map((u) => `<img src="${escapeHtml(u)}" class="rounded-2xl max-h-80 w-full object-cover border border-zinc-200 dark:border-zinc-800">`).join('')}</div>`
            : '';

        return `
            <article class="p-4 border-b border-zinc-200 dark:border-zinc-800 hover:bg-zinc-50/70 dark:hover:bg-zinc-950/60 transition">
                ${repostBanner}
                <div class="flex gap-3">
                    <button onclick="FlinchApp.openProfile('${escapeHtml(item.username)}')">${avatarHtml(item.avatar_url, item.display_name)}</button>
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-1.5 min-w-0 flex-wrap">
                                <button onclick="FlinchApp.openProfile('${escapeHtml(item.username)}')" class="font-bold text-sm hover:underline truncate">${escapeHtml(item.display_name)}${verifiedBadge(item.is_verified, item.verification_tier)}</button>
                                <span class="text-xs text-zinc-500 truncate">@${escapeHtml(item.username)} · ${escapeHtml(item.creator_role)}</span>
                                <span class="text-[11px] px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400">${escapeHtml(item.category)}</span>
                            </div>
                        </div>
                        <p class="mt-1.5 text-[15px] leading-relaxed whitespace-pre-wrap break-words">${escapeHtml(item.content)}</p>
                        ${mediaHtml}
                        <div class="flex items-center justify-between max-w-md mt-3 text-zinc-500 text-sm">
                            <button onclick="FlinchApp.openThread('${item.id}')" class="flex items-center gap-1.5 hover:text-flinch-500"><i class="ph ph-chat-circle text-lg"></i><span>${item.replies_count || 0}</span></button>
                            <button onclick="FlinchApp.toggleRepost('${item.id}')" class="flex items-center gap-1.5 hover:text-emerald-500 ${item.is_reposted ? 'text-emerald-500' : ''}"><i class="ph ph-repeat text-lg"></i><span>${item.reposts_count || 0}</span></button>
                            <button onclick="FlinchApp.toggleLike('post', '${item.id}')" class="flex items-center gap-1.5 hover:text-rose-500 ${item.is_liked ? 'text-rose-500' : ''}"><i class="${item.is_liked ? 'ph-fill' : 'ph'} ph-heart text-lg"></i><span>${item.likes_count || 0}</span></button>
                            <button onclick="FlinchApp.toggleBookmark('post', '${item.id}')" class="flex items-center gap-1.5 hover:text-flinch-500 ${item.is_bookmarked ? 'text-flinch-500' : ''}"><i class="${item.is_bookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple text-lg"></i></button>
                        </div>
                    </div>
                </div>
            </article>`;
    }

    async function renderProjects(root) {
        const disciplines = ['', 'Designer', 'Artist', 'Actor', 'Filmmaker', '3D Creator', 'Photographer', 'Musician'];
        const bar = `
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4">
                <div class="flex items-center justify-between mb-3">
                    <h1 class="text-lg font-bold">Creator Showcase</h1>
                    <button onclick="FlinchApp.openProjectModal()" class="text-xs font-semibold px-3 py-1.5 rounded-full bg-flinch-500 text-white">+ Publish Project</button>
                </div>
                <div class="flex gap-2 overflow-x-auto pb-1">
                    ${disciplines.map((d) => `<button onclick="FlinchApp.filterDiscipline('${d}')" class="px-3 py-1 rounded-full text-xs font-medium shrink-0 ${state.discipline === d ? 'bg-zinc-900 dark:bg-white text-white dark:text-black' : 'bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400'}">${d || 'All'}</button>`).join('')}
                </div>
            </div>`;

        try {
            const data = await api(`/projects?discipline=${encodeURIComponent(state.discipline)}`);
            const grid = data.projects.length
                ? `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4">${data.projects.map(renderProjectCard).join('')}</div>`
                : '<div class="p-10 text-center text-sm text-zinc-500">No projects published in this discipline yet.</div>';
            root.innerHTML = bar + grid;
        } catch (e) {
            root.innerHTML = bar + `<div class="p-8 text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    function renderProjectCard(pr) {
        const cover = pr.cover_url
            ? `<img src="${escapeHtml(pr.cover_url)}" class="w-full h-44 object-cover bg-zinc-200 dark:bg-zinc-800">`
            : `<div class="w-full h-44 bg-gradient-to-br from-flinch-500/20 to-purple-500/20 flex items-center justify-center"><i class="ph ph-sparkle text-3xl text-flinch-500"></i></div>`;
        return `
            <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl overflow-hidden flex flex-col justify-between">
                <div>
                    <button onclick="FlinchApp.openProjectDetail('${escapeHtml(pr.slug)}')" class="block w-full text-left">${cover}</button>
                    <div class="p-3.5">
                        <div class="flex items-center justify-between text-xs text-zinc-500 mb-1">
                            <span>${escapeHtml(pr.discipline)}</span>
                            <span>${pr.views_count || 0} views</span>
                        </div>
                        <button onclick="FlinchApp.openProjectDetail('${escapeHtml(pr.slug)}')" class="font-bold text-base hover:underline text-left">${escapeHtml(pr.title)}</button>
                        <p class="text-xs text-zinc-500 mt-1 line-clamp-2">${escapeHtml(pr.summary)}</p>
                    </div>
                </div>
                <div class="px-3.5 pb-3.5 flex items-center justify-between pt-2 border-t border-zinc-100 dark:border-zinc-900">
                    <button onclick="FlinchApp.openProfile('${escapeHtml(pr.username)}')" class="flex items-center gap-2 text-xs font-medium">
                        ${avatarHtml(pr.avatar_url, pr.display_name, 'w-6 h-6')}
                        <span>${escapeHtml(pr.display_name)}${verifiedBadge(pr.is_verified, pr.verification_tier)}</span>
                    </button>
                    <div class="flex items-center gap-3 text-xs text-zinc-500">
                        <button onclick="FlinchApp.toggleLike('project', '${pr.id}')" class="flex items-center gap-1 ${pr.is_liked ? 'text-rose-500' : ''}"><i class="${pr.is_liked ? 'ph-fill' : 'ph'} ph-heart"></i>${pr.likes_count || 0}</button>
                        <button onclick="FlinchApp.toggleBookmark('project', '${pr.id}')" class="${pr.is_bookmarked ? 'text-flinch-500' : ''}"><i class="${pr.is_bookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple"></i></button>
                    </div>
                </div>
            </div>`;
    }

    async function renderExplore(root) {
        const header = `<div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 font-bold text-lg">Explore ${state.searchQuery ? `· "${escapeHtml(state.searchQuery)}"` : ''}</div>`;
        try {
            const data = await api(`/explore?q=${encodeURIComponent(state.searchQuery)}`);
            const creatorsHtml = data.creators.map((c) => `
                <div class="flex items-center justify-between p-4 border-b border-zinc-200 dark:border-zinc-800">
                    <button onclick="FlinchApp.openProfile('${escapeHtml(c.username)}')" class="flex items-center gap-3 text-left">
                        ${avatarHtml(c.avatar_url, c.display_name)}
                        <div>
                            <div class="font-bold text-sm">${escapeHtml(c.display_name)}${verifiedBadge(c.is_verified, c.verification_tier)}</div>
                            <div class="text-xs text-zinc-500">@${escapeHtml(c.username)} · ${escapeHtml(c.creator_role)} · ${c.followers_count} followers</div>
                        </div>
                    </button>
                </div>`).join('');
            const postsHtml = data.posts.map(renderPostCard).join('');
            root.innerHTML = header + (creatorsHtml || '') + (postsHtml || '<div class="p-8 text-center text-sm text-zinc-500">No matching results found.</div>');
        } catch (e) {
            root.innerHTML = header + `<div class="p-8 text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    async function renderNotifications(root) {
        if (!state.user) {
            root.innerHTML = '<div class="p-10 text-center space-y-3"><p class="text-sm text-zinc-500">Sign in to view real-time notifications.</p><button onclick="FlinchApp.openAuthModal()" class="px-5 py-2 rounded-full bg-flinch-500 text-white text-sm font-semibold">Sign in</button></div>';
            return;
        }
        try {
            const data = await api('/notifications');
            state.unreadCount = data.unread_count || 0;
            updateNotifBadge();
            const header = `
                <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 flex items-center justify-between">
                    <h1 class="font-bold text-lg">Notifications</h1>
                    <button onclick="FlinchApp.markAllNotifsRead()" class="text-xs font-semibold text-flinch-500 hover:underline">Mark all read</button>
                </div>`;
            const list = data.notifications.length
                ? data.notifications.map((n) => `
                    <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 flex items-start gap-3 ${n.is_read ? '' : 'bg-flinch-500/5'}">
                        ${avatarHtml(n.actor_avatar, n.actor_name || 'F', 'w-9 h-9')}
                        <div class="flex-1 text-sm">
                            <p>${escapeHtml(n.message)}</p>
                            <span class="text-xs text-zinc-500">${escapeHtml(n.created_at)}</span>
                        </div>
                    </div>`).join('')
                : '<div class="p-10 text-center text-sm text-zinc-500">No notifications yet.</div>';
            root.innerHTML = header + list;
        } catch (e) {
            root.innerHTML = `<div class="p-8 text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    async function markAllNotifsRead() {
        await api('/notifications/read-all', { method: 'POST' });
        state.unreadCount = 0;
        updateNotifBadge();
        renderMainView();
    }

    async function renderBookmarks(root) {
        if (!state.user) {
            root.innerHTML = '<div class="p-10 text-center text-sm text-zinc-500">Sign in to view your saved projects and posts.</div>';
            return;
        }
        const header = '<div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 font-bold text-lg">Saved Bookmarks</div>';
        const data = await api('/interactions/bookmarks');
        const projectsHtml = data.projects.length ? `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4 border-b border-zinc-200 dark:border-zinc-800">${data.projects.map(renderProjectCard).join('')}</div>` : '';
        const postsHtml = data.posts.map(renderPostCard).join('');
        root.innerHTML = header + projectsHtml + (postsHtml || (!projectsHtml ? '<div class="p-10 text-center text-sm text-zinc-500">Nothing bookmarked yet.</div>' : ''));
    }

    async function renderDashboard(root) {
        if (!state.user) {
            root.innerHTML = '<div class="p-10 text-center space-y-3"><p class="text-sm text-zinc-500">Sign in to access your Creator Studio Dashboard.</p><button onclick="FlinchApp.openAuthModal()" class="px-5 py-2 rounded-full bg-flinch-500 text-white text-sm font-semibold">Sign in</button></div>';
            return;
        }
        try {
            const data = await api('/dashboard/overview');
            const m = data.metrics;
            root.innerHTML = `
                <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 flex items-center justify-between">
                    <div>
                        <h1 class="font-bold text-lg">Creator Studio</h1>
                        <p class="text-xs text-zinc-500">Portfolio metrics & verification status</p>
                    </div>
                    ${state.user.is_verified ? '<span class="px-3 py-1 rounded-full bg-flinch-500/15 text-flinch-500 text-xs font-semibold">Verified Creator</span>' : '<button onclick="FlinchApp.openVerificationModal()" class="px-3.5 py-1.5 rounded-full border border-flinch-500 text-flinch-500 text-xs font-semibold hover:bg-flinch-500 hover:text-white transition">Apply for Verification</button>'}
                </div>
                <div class="p-4 grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Followers</div><div class="text-2xl font-bold mt-1">${m.followers_count}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Project Views</div><div class="text-2xl font-bold mt-1">${m.project_views}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Total Likes</div><div class="text-2xl font-bold mt-1">${m.project_likes + m.post_likes}</div></div>
                    <div class="p-4 rounded-2xl border border-zinc-200 dark:border-zinc-800"><div class="text-xs text-zinc-500">Bookmarks</div><div class="text-2xl font-bold mt-1">${m.project_bookmarks}</div></div>
                </div>
                <div class="p-4 border-t border-zinc-200 dark:border-zinc-800">
                    <div class="flex items-center justify-between mb-3">
                        <h2 class="font-bold text-base">Your Portfolio Projects (${data.projects.length})</h2>
                        <button onclick="FlinchApp.openProjectModal()" class="text-xs font-semibold text-flinch-500">+ Add Project</button>
                    </div>
                    <div class="space-y-2">
                        ${data.projects.map((pr) => `
                            <div class="p-3 rounded-xl border border-zinc-200 dark:border-zinc-800 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-sm">${escapeHtml(pr.title)} <span class="text-[11px] px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-500 ml-1">${escapeHtml(pr.status)}</span></div>
                                    <div class="text-xs text-zinc-500">${escapeHtml(pr.discipline)} · ${pr.views_count} views · ${pr.likes_count} likes</div>
                                </div>
                                <button onclick="FlinchApp.deleteProject('${pr.id}')" class="text-xs text-red-500 hover:underline">Delete</button>
                            </div>`).join('') || '<div class="text-sm text-zinc-500">No projects created yet.</div>'}
                    </div>
                </div>`;
        } catch (e) {
            root.innerHTML = `<div class="p-8 text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    async function renderProfile(root) {
        try {
            const pData = await api(`/creators/${encodeURIComponent(state.profileUsername)}`);
            const c = pData.creator;
            const isOwn = state.user && state.user.id === c.id;
            const [postsData, projData] = await Promise.all([
                api(`/posts?username=${encodeURIComponent(c.username)}`),
                api(`/projects?username=${encodeURIComponent(c.username)}`),
            ]);

            root.innerHTML = `
                <div class="h-36 bg-gradient-to-r from-zinc-200 to-zinc-300 dark:from-zinc-900 dark:to-zinc-800">
                    ${c.banner_url ? `<img src="${escapeHtml(c.banner_url)}" class="w-full h-full object-cover">` : ''}
                </div>
                <div class="px-4 pb-4 border-b border-zinc-200 dark:border-zinc-800">
                    <div class="flex justify-between items-end -mt-10 mb-3">
                        <div class="ring-4 ring-white dark:ring-black rounded-full">${avatarHtml(c.avatar_url, c.display_name, 'w-20 h-20')}</div>
                        ${isOwn
                            ? '<button onclick="FlinchApp.openEditProfileModal()" class="px-4 py-1.5 rounded-full border border-zinc-300 dark:border-zinc-700 text-sm font-semibold">Edit profile</button>'
                            : `<button onclick="FlinchApp.toggleFollow('${c.id}', this)" class="px-4 py-1.5 rounded-full text-sm font-semibold ${c.is_following ? 'border border-zinc-300 dark:border-zinc-700' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}">${c.is_following ? 'Following' : 'Follow'}</button>`}
                    </div>
                    <h1 class="text-xl font-bold">${escapeHtml(c.display_name)}${verifiedBadge(c.is_verified, c.verification_tier)}</h1>
                    <div class="text-sm text-zinc-500">@${escapeHtml(c.username)} · ${escapeHtml(c.creator_role)}</div>
                    ${c.bio ? `<p class="mt-2.5 text-sm">${escapeHtml(c.bio)}</p>` : ''}
                    <div class="flex gap-4 mt-3 text-sm">
                        <span><strong>${c.following_count}</strong> <span class="text-zinc-500">Following</span></span>
                        <span><strong>${c.followers_count}</strong> <span class="text-zinc-500">Followers</span></span>
                        <span><strong>${c.projects_count}</strong> <span class="text-zinc-500">Projects</span></span>
                    </div>
                </div>
                ${projData.projects.length ? `<div class="p-4 border-b border-zinc-200 dark:border-zinc-800"><h3 class="font-bold text-sm mb-3">Portfolio</h3><div class="grid grid-cols-1 sm:grid-cols-2 gap-3">${projData.projects.map(renderProjectCard).join('')}</div></div>` : ''}
                <div>${postsData.posts.map(renderPostCard).join('') || '<div class="p-8 text-center text-sm text-zinc-500">No updates posted yet.</div>'}</div>`;
        } catch (e) {
            root.innerHTML = `<div class="p-8 text-sm text-red-500">${escapeHtml(e.message)}</div>`;
        }
    }

    async function toggleLike(type, id) {
        if (!state.user) return openAuthModal();
        try {
            await api('/interactions/like', { method: 'POST', body: JSON.stringify({ target_type: type, target_id: id }) });
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function toggleBookmark(type, id) {
        if (!state.user) return openAuthModal();
        try {
            const res = await api('/interactions/bookmark', { method: 'POST', body: JSON.stringify({ target_type: type, target_id: id }) });
            toast(res.bookmarked ? 'Saved to bookmarks' : 'Removed from bookmarks');
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function toggleRepost(postId) {
        if (!state.user) return openAuthModal();
        try {
            await api(`/interactions/repost/${postId}`, { method: 'POST' });
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function toggleFollow(userId, btn) {
        if (!state.user) return openAuthModal();
        try {
            const res = await api(`/interactions/follow/${userId}`, { method: 'POST' });
            if (btn) btn.textContent = res.following ? 'Following' : 'Follow';
            loadRisingCreators();
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function deleteProject(id) {
        try {
            await api(`/projects/${id}`, { method: 'DELETE' });
            toast('Project deleted');
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    function openModal(html) {
        const root = document.getElementById('modal-root');
        root.innerHTML = `<div class="bg-white dark:bg-zinc-950 border border-zinc-200 dark:border-zinc-800 rounded-2xl w-full max-w-md p-6 relative max-h-[90vh] overflow-y-auto">${html}</div>`;
        root.classList.remove('hidden');
    }

    function closeModal() {
        const root = document.getElementById('modal-root');
        root.classList.add('hidden');
        root.innerHTML = '';
    }

    function openAuthModal(mode = 'login') {
        const isReg = mode === 'register';
        openModal(`
            <div class="flex justify-between items-center mb-4">
                <h2 class="text-xl font-bold">${isReg ? 'Create Creator Account' : 'Sign in to Flinch'}</h2>
                <button onclick="FlinchApp.closeModal()" class="text-zinc-400 hover:text-zinc-600"><i class="ph ph-x text-xl"></i></button>
            </div>
            <form onsubmit="FlinchApp.handleAuthSubmit(event, '${mode}')" class="space-y-3">
                ${isReg ? `
                    <input name="username" required placeholder="Username (e.g. studio_nova)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <input name="display_name" required placeholder="Display Name" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <input name="email" type="email" required placeholder="Email address" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <select name="creator_role" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <option value="Designer">Designer</option>
                        <option value="Artist">Artist</option>
                        <option value="Actor">Actor</option>
                        <option value="Filmmaker">Filmmaker</option>
                        <option value="3D Creator">3D Creator</option>
                        <option value="Photographer">Photographer</option>
                        <option value="Musician">Musician</option>
                        <option value="Writer">Writer</option>
                    </select>
                ` : `
                    <input name="identifier" required placeholder="Username or Email" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                `}
                <input name="password" type="password" required placeholder="Password (min 8 chars)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <button type="submit" class="w-full py-2.5 rounded-full bg-flinch-500 text-white font-semibold text-sm">${isReg ? 'Create Account' : 'Sign in'}</button>
            </form>
            <div class="my-4 text-center text-xs text-zinc-500">Or continue with</div>
            <div class="grid grid-cols-5 gap-2">
                <a href="/api/oauth/github/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-github-logo text-xl"></i></a>
                <a href="/api/oauth/x/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-x-logo text-xl"></i></a>
                <a href="/api/oauth/tiktok/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-tiktok-logo text-xl"></i></a>
                <a href="/api/oauth/google/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-google-logo text-xl"></i></a>
                <a href="/api/oauth/facebook/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-facebook-logo text-xl"></i></a>
            </div>
            <div class="mt-4 text-center text-xs text-zinc-500">
                ${isReg
                    ? 'Already on Flinch? <button onclick="FlinchApp.openAuthModal(\'login\')" class="text-flinch-500 font-semibold">Sign in</button>'
                    : 'New creator? <button onclick="FlinchApp.openAuthModal(\'register\')" class="text-flinch-500 font-semibold">Create account</button>'}
            </div>`);
    }

    async function handleAuthSubmit(ev, mode) {
        ev.preventDefault();
        const form = new FormData(ev.target);
        const payload = Object.fromEntries(form.entries());
        try {
            const endpoint = mode === 'register' ? '/auth/register' : '/auth/login';
            const data = await api(endpoint, { method: 'POST', body: JSON.stringify(payload) });
            setTokens(data.access_token, data.refresh_token);
            state.user = data.user;
            closeModal();
            renderSidebarUser();
            startNotificationStream();
            toast(`Welcome, ${data.user.display_name}`);
            renderMainView();
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function logout() {
        try {
            await api('/auth/logout', { method: 'POST', body: JSON.stringify({ refresh_token: state.refreshToken }) });
        } catch (e) {
        }
        clearSession();
        renderMainView();
    }

    function openProjectModal() {
        if (!state.user) return openAuthModal();
        openModal(`
            <div class="flex justify-between items-center mb-4">
                <h2 class="text-xl font-bold">Publish Portfolio Project</h2>
                <button onclick="FlinchApp.closeModal()" class="text-zinc-400"><i class="ph ph-x text-xl"></i></button>
            </div>
            <form onsubmit="FlinchApp.handleProjectSubmit(event)" class="space-y-3">
                <input name="title" required placeholder="Project Title" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input name="summary" required placeholder="Short one-line summary" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <select name="discipline" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <option value="Designer">Designer</option>
                    <option value="Artist">Artist</option>
                    <option value="Actor">Actor</option>
                    <option value="Filmmaker">Filmmaker</option>
                    <option value="3D Creator">3D Creator</option>
                    <option value="Photographer">Photographer</option>
                    <option value="Musician">Musician</option>
                </select>
                <input name="cover_url" placeholder="Cover Image URL (or upload below)" id="proj-cover-url" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input type="file" accept="image/*" onchange="FlinchApp.uploadToField(this, 'proj-cover-url')" class="text-xs text-zinc-500">
                <textarea name="description" rows="4" placeholder="Project breakdown, tools, cast, or process notes..." class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>
                <input name="external_url" placeholder="Live Demo / Reel URL (optional)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <button type="submit" class="w-full py-2.5 rounded-full bg-flinch-500 text-white font-semibold text-sm">Publish Project</button>
            </form>`);
    }

    async function uploadToField(input, fieldId) {
        if (!input.files || !input.files[0]) return;
        const fd = new FormData();
        fd.append('file', input.files[0]);
        try {
            const res = await api('/uploads', { method: 'POST', body: fd });
            const el = document.getElementById(fieldId);
            if (el) el.value = res.url;
            toast('Image uploaded');
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function handleProjectSubmit(ev) {
        ev.preventDefault();
        const fd = new FormData(ev.target);
        const payload = Object.fromEntries(fd.entries());
        try {
            await api('/projects', { method: 'POST', body: JSON.stringify(payload) });
            closeModal();
            toast('Project published to Showcase');
            navigate('projects');
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function openProjectDetail(slug) {
        try {
            const data = await api(`/projects/${encodeURIComponent(slug)}`);
            const pr = data.project;
            openModal(`
                <div class="flex justify-between items-center mb-3">
                    <span class="text-xs font-semibold text-flinch-500">${escapeHtml(pr.discipline)}</span>
                    <button onclick="FlinchApp.closeModal()" class="text-zinc-400"><i class="ph ph-x text-xl"></i></button>
                </div>
                ${pr.cover_url ? `<img src="${escapeHtml(pr.cover_url)}" class="w-full h-48 object-cover rounded-xl mb-3">` : ''}
                <h2 class="text-xl font-bold">${escapeHtml(pr.title)}</h2>
                <p class="text-xs text-zinc-500 mb-3">By ${escapeHtml(pr.display_name)}${verifiedBadge(pr.is_verified, pr.verification_tier)} · ${pr.views_count} views</p>
                <p class="text-sm whitespace-pre-wrap leading-relaxed mb-4">${escapeHtml(pr.description || pr.summary)}</p>
                ${pr.external_url ? `<a href="${escapeHtml(pr.external_url)}" target="_blank" rel="noopener" class="inline-block mb-4 text-xs font-semibold text-flinch-500 hover:underline">View External Link ↗</a>` : ''}
                <div class="border-t border-zinc-200 dark:border-zinc-800 pt-3">
                    <h4 class="text-xs font-bold uppercase text-zinc-500 mb-2">Critiques & Comments (${data.comments.length})</h4>
                    <div class="space-y-2 max-h-40 overflow-y-auto mb-3">
                        ${data.comments.map((cm) => `<div class="text-xs"><strong>${escapeHtml(cm.display_name)}:</strong> ${escapeHtml(cm.content)}</div>`).join('') || '<div class="text-xs text-zinc-500">No comments yet.</div>'}
                    </div>
                    ${state.user ? `<div class="flex gap-2"><input id="proj-comment-input" placeholder="Leave feedback..." class="flex-1 px-3 py-1.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-xs outline-none"><button onclick="FlinchApp.addProjectComment('${pr.id}', '${escapeHtml(pr.slug)}')" class="px-3 py-1.5 rounded-full bg-flinch-500 text-white text-xs font-semibold">Send</button></div>` : ''}
                </div>`);
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function addProjectComment(projectId, slug) {
        const input = document.getElementById('proj-comment-input');
        const content = (input?.value || '').trim();
        if (!content) return;
        try {
            await api(`/projects/${projectId}/comments`, { method: 'POST', body: JSON.stringify({ content }) });
            openProjectDetail(slug);
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function openThread(postId) {
        try {
            const data = await api(`/posts/${postId}`);
            const p = data.post;
            openModal(`
                <div class="flex justify-between items-center mb-3">
                    <h3 class="font-bold text-base">Update Thread</h3>
                    <button onclick="FlinchApp.closeModal()" class="text-zinc-400"><i class="ph ph-x text-xl"></i></button>
                </div>
                <div class="pb-3 border-b border-zinc-200 dark:border-zinc-800">
                    <div class="font-bold text-sm">${escapeHtml(p.display_name)}${verifiedBadge(p.is_verified, p.verification_tier)} <span class="text-xs font-normal text-zinc-500">@${escapeHtml(p.username)}</span></div>
                    <p class="mt-1.5 text-sm">${escapeHtml(p.content)}</p>
                </div>
                <div class="py-3 space-y-2.5 max-h-56 overflow-y-auto">
                    ${data.replies.map((r) => `<div class="text-xs border-l-2 border-zinc-200 dark:border-zinc-800 pl-3"><strong>${escapeHtml(r.display_name)}</strong>: ${escapeHtml(r.content)}</div>`).join('') || '<div class="text-xs text-zinc-500">No replies yet.</div>'}
                </div>
                ${state.user ? `<div class="flex gap-2 pt-2"><input id="reply-content" placeholder="Write a reply..." class="flex-1 px-3 py-2 rounded-full bg-zinc-100 dark:bg-zinc-900 text-xs outline-none"><button onclick="FlinchApp.submitReply('${p.id}')" class="px-4 py-2 rounded-full bg-flinch-500 text-white text-xs font-semibold">Reply</button></div>` : ''}`);
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function submitReply(parentId) {
        const input = document.getElementById('reply-content');
        const content = (input?.value || '').trim();
        if (!content) return;
        try {
            await api('/posts', { method: 'POST', body: JSON.stringify({ content, parent_id: parentId, category: 'Reply' }) });
            openThread(parentId);
        } catch (e) {
            toast(e.message, true);
        }
    }

    function openEditProfileModal() {
        const u = state.user;
        openModal(`
            <div class="flex justify-between items-center mb-4">
                <h2 class="text-xl font-bold">Edit Creator Profile</h2>
                <button onclick="FlinchApp.closeModal()" class="text-zinc-400"><i class="ph ph-x text-xl"></i></button>
            </div>
            <form onsubmit="FlinchApp.saveProfile(event)" class="space-y-3">
                <input name="display_name" value="${escapeHtml(u.display_name)}" required placeholder="Display Name" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input name="creator_role" value="${escapeHtml(u.creator_role)}" placeholder="Discipline (Designer, Actor...)" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <textarea name="bio" rows="3" placeholder="Creator bio" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">${escapeHtml(u.bio)}</textarea>
                <input name="avatar_url" id="edit-avatar-url" value="${escapeHtml(u.avatar_url)}" placeholder="Avatar URL" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input type="file" accept="image/*" onchange="FlinchApp.uploadToField(this, 'edit-avatar-url')" class="text-xs text-zinc-500">
                <input name="website_url" value="${escapeHtml(u.website_url)}" placeholder="Portfolio Website" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <button type="submit" class="w-full py-2.5 rounded-full bg-flinch-500 text-white font-semibold text-sm">Save Changes</button>
            </form>`);
    }

    async function saveProfile(ev) {
        ev.preventDefault();
        const payload = Object.fromEntries(new FormData(ev.target).entries());
        try {
            const data = await api('/creators/me', { method: 'PATCH', body: JSON.stringify(payload) });
            state.user = data.user;
            closeModal();
            renderSidebarUser();
            renderMainView();
            toast('Profile updated');
        } catch (e) {
            toast(e.message, true);
        }
    }

    function openVerificationModal() {
        openModal(`
            <div class="flex justify-between items-center mb-4">
                <h2 class="text-xl font-bold">Creator Verification</h2>
                <button onclick="FlinchApp.closeModal()" class="text-zinc-400"><i class="ph ph-x text-xl"></i></button>
            </div>
            <form onsubmit="FlinchApp.submitVerification(event)" class="space-y-3">
                <select name="tier" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <option value="creator">Creator Badge</option>
                    <option value="notable">Notable Artist / Actor</option>
                    <option value="studio">Verified Studio</option>
                </select>
                <input name="discipline" value="${escapeHtml(state.user?.creator_role || 'Creator')}" required placeholder="Primary Discipline" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input name="portfolio_url" type="url" required placeholder="Official Portfolio / IMDb / Behance URL" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <textarea name="notes" rows="3" placeholder="Tell us about your notable works..." class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>
                <button type="submit" class="w-full py-2.5 rounded-full bg-flinch-500 text-white font-semibold text-sm">Submit Request</button>
            </form>`);
    }

    async function submitVerification(ev) {
        ev.preventDefault();
        const payload = Object.fromEntries(new FormData(ev.target).entries());
        try {
            await api('/verification/request', { method: 'POST', body: JSON.stringify(payload) });
            closeModal();
            toast('Verification request submitted');
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function init() {
        initTheme();
        parseOAuthCallbackHash();
        await loadSession();
        loadRisingCreators();
        navigate('home');
    }

    document.addEventListener('DOMContentLoaded', init);

    return {
        navigate,
        toggleTheme,
        openAuthModal,
        handleAuthSubmit,
        logout,
        openMyProfile,
        openProfile,
        runSearch,
        filterDiscipline,
        switchFeedTab,
        uploadComposerImage,
        submitPost,
        toggleLike,
        toggleBookmark,
        toggleRepost,
        toggleFollow,
        openProjectModal,
        uploadToField,
        handleProjectSubmit,
        openProjectDetail,
        addProjectComment,
        deleteProject,
        openThread,
        submitReply,
        openEditProfileModal,
        saveProfile,
        openVerificationModal,
        submitVerification,
        markAllNotifsRead,
        closeModal,
    };
})();
```

---

### InfinityFree Pre-Deployment Checklist
1. **Turso Setup:** Create a Turso DB, apply `api/database/schema.sql`, and copy the HTTPS URL + Auth Token into `htdocs/api/config/config.php`.
2. **JWT Secret:** Replace `REPLACE_WITH_64_CHAR_RANDOM_HEX_SECRET_KEY` in `config.php` with a unique 64-character random string.
3. **OAuth Callback URLs:** In your GitHub, X, TikTok, Google, and Facebook developer consoles, register the callback URLs matching:
   - `https://your-site.infinityfreeapp.com/api/oauth/github/callback`
   - `https://your-site.infinityfreeapp.com/api/oauth/x/callback`
   - `https://your-site.infinityfreeapp.com/api/oauth/tiktok/callback`
   - `https://your-site.infinityfreeapp.com/api/oauth/google/callback`
   - `https://your-site.infinityfreeapp.com/api/oauth/facebook/callback`
4. **Upload Permissions:** Upload all files inside `htdocs/` via FTP/File Manager and verify the `uploads/` folder exists and is writable (`755`).
