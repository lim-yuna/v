Below are **only the new and updated files** required to add dedicated pages, clean URLs, onboarding, settings/devices/account deletion, automatic notifications, tags & preference-filtered search suggestions, rich composer tools (formatting, image drag-drop/paste, video uploads), E2EE private chat, user status with expiry, username availability checks, and automatic PHP SEO profiles (`/@username`).

Files from the previous setup that require no changes (`api/.htaccess`, `uploads/.htaccess`, `TursoClient.php`, `JwtService.php`, `Request.php`, `Response.php`, `Validator.php`, `Router.php`, `ProjectController.php`, `InteractionController.php`, `NotificationController.php`, `VerificationController.php`, `DashboardController.php`, `terms.html`, `privacy.html`) are omitted.

---

### 1. Database Migration (`htdocs/api/database/migration_v2.sql`)

Run this migration against your Turso database.

```sql
PRAGMA foreign_keys = ON;

ALTER TABLE users ADD COLUMN first_name TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN last_name TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN birth_month INTEGER DEFAULT NULL;
ALTER TABLE users ADD COLUMN birth_year INTEGER DEFAULT NULL;
ALTER TABLE users ADD COLUMN gender TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN tags TEXT NOT NULL DEFAULT '[]';
ALTER TABLE users ADD COLUMN preferred_tags TEXT NOT NULL DEFAULT '[]';
ALTER TABLE users ADD COLUMN status_text TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN status_duration TEXT NOT NULL DEFAULT '1d';
ALTER TABLE users ADD COLUMN status_expires_at TEXT DEFAULT NULL;
ALTER TABLE users ADD COLUMN e2e_public_key TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN e2e_key_backup TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN onboarding_completed INTEGER NOT NULL DEFAULT 0;

ALTER TABLE posts ADD COLUMN tags TEXT NOT NULL DEFAULT '[]';

ALTER TABLE refresh_tokens ADD COLUMN device_name TEXT NOT NULL DEFAULT 'Unknown Device';
ALTER TABLE refresh_tokens ADD COLUMN ip_address TEXT NOT NULL DEFAULT '';
ALTER TABLE refresh_tokens ADD COLUMN user_agent TEXT NOT NULL DEFAULT '';
ALTER TABLE refresh_tokens ADD COLUMN last_used_at TEXT NOT NULL DEFAULT '';

CREATE TABLE IF NOT EXISTS search_logs (
    id TEXT PRIMARY KEY,
    keyword TEXT NOT NULL UNIQUE,
    hits INTEGER NOT NULL DEFAULT 1,
    tags TEXT NOT NULL DEFAULT '[]',
    last_searched_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS messages (
    id TEXT PRIMARY KEY,
    sender_id TEXT NOT NULL,
    recipient_id TEXT NOT NULL,
    ciphertext TEXT NOT NULL,
    iv TEXT NOT NULL,
    sender_public_key TEXT NOT NULL,
    recipient_public_key TEXT NOT NULL,
    is_read INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    FOREIGN KEY (sender_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (recipient_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_messages_pair ON messages(sender_id, recipient_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_messages_recipient ON messages(recipient_id, is_read, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_search_logs_hits ON search_logs(hits DESC, last_searched_at DESC);
```

---

### 2. Updated Routing & Config

#### `htdocs/.htaccess`
```apache
RewriteEngine On
RewriteCond %{REQUEST_URI} ^/api/ [NC]
RewriteRule ^ - [L]
RewriteRule ^@([a-zA-Z0-9_]+)/?$ profile.php?username=$1 [QSA,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)/$ /$1 [R=301,L]
RewriteCond %{REQUEST_FILENAME}.html -f
RewriteRule ^([a-zA-Z0-9_-]+)$ $1.html [L]
RewriteRule ^ index.html [L]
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
        'max_bytes' => 9437184,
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

### 3. Updated Core & Controllers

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
            'SELECT id, username, email, first_name, last_name, display_name, bio, creator_role, birth_month, birth_year, gender, tags, preferred_tags, status_text, status_duration, status_expires_at, e2e_public_key, onboarding_completed, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$payload['sub']]
        );
        if ($user !== null) {
            $user['tags'] = json_decode((string)($user['tags'] ?? '[]'), true) ?: [];
            $user['preferred_tags'] = json_decode((string)($user['preferred_tags'] ?? '[]'), true) ?: [];
            if (!empty($user['status_expires_at']) && strtotime((string)$user['status_expires_at']) < time()) {
                $user['status_text'] = '';
                $user['status_expires_at'] = null;
            }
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

#### `htdocs/api/controllers/AuthController.php`
```php
<?php
declare(strict_types=1);

class AuthController
{
    private array $reservedUsernames = [
        'login', 'register', 'onboarding', 'settings', 'messages', 'explore',
        'showcase', 'notifications', 'bookmarks', 'studio', 'terms', 'privacy',
        'api', 'uploads', 'assets', 'admin', 'profile', 'health', 'index',
    ];

    public function __construct(
        private TursoClient $db,
        private JwtService $jwt,
        private array $config
    ) {}

    public function checkUsername(Request $req): void
    {
        $username = strtolower(Validator::cleanString($req->queryParam('username', ''), 24));
        if (!Validator::isValidUsername($username)) {
            Response::success(['available' => false, 'valid' => false, 'reason' => '3-24 characters, letters, numbers, underscores only']);
        }
        if (in_array($username, $this->reservedUsernames, true)) {
            Response::success(['available' => false, 'valid' => false, 'reason' => 'This username is reserved']);
        }
        $existing = $this->db->queryOne('SELECT id FROM users WHERE username = ?', [$username]);
        if ($existing !== null && ($req->user === null || $existing['id'] !== $req->user['id'])) {
            Response::success(['available' => false, 'valid' => true, 'reason' => 'Username is already taken']);
        }
        Response::success(['available' => true, 'valid' => true]);
    }

    public function register(Request $req): void
    {
        $username = strtolower(Validator::cleanString($req->input('username'), 24));
        $email = strtolower(Validator::cleanString($req->input('email'), 120));
        $password = (string)$req->input('password', '');
        $firstName = Validator::cleanString($req->input('first_name', ''), 40);
        $lastName = Validator::cleanString($req->input('last_name', ''), 40);
        $displayName = Validator::cleanString($req->input('display_name', ''), 50);
        $creatorRole = Validator::cleanString($req->input('creator_role', 'Creator'), 40);

        if (!Validator::isValidUsername($username) || in_array($username, $this->reservedUsernames, true)) {
            Response::error('Username is invalid or reserved (3-24 letters, numbers, underscores)', 422);
        }
        if (!Validator::isValidEmail($email)) {
            Response::error('Valid email address is required', 422);
        }
        if (strlen($password) < 8) {
            Response::error('Password must be at least 8 characters', 422);
        }
        if ($displayName === '') {
            $full = trim($firstName . ' ' . $lastName);
            $displayName = $full !== '' ? $full : $username;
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

        $this->db->batch([
            [
                'sql' => 'INSERT INTO users (id, username, email, password_hash, first_name, last_name, display_name, creator_role, onboarding_completed, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, 0, ?, ?)',
                'params' => [$userId, $username, $email, $hash, $firstName, $lastName, $displayName, $creatorRole, $now, $now],
            ],
            [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, NULL, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $userId,
                    'system',
                    'user',
                    $userId,
                    'Welcome to Flinch, ' . $displayName . '! Complete your creator profile and publish your first project.',
                    $now,
                ],
            ],
        ]);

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
        $this->notifyLogin($user['id']);

        Response::success([
            'user' => $user,
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'expires_in' => $this->config['jwt']['access_ttl'],
        ]);
    }

    public function completeOnboarding(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);

        $firstName = Validator::cleanString($req->input('first_name', $user['first_name']), 40);
        $lastName = Validator::cleanString($req->input('last_name', $user['last_name']), 40);
        $username = strtolower(Validator::cleanString($req->input('username', $user['username']), 24));
        $creatorRole = Validator::cleanString($req->input('creator_role', $user['creator_role']), 40);
        $gender = Validator::cleanString($req->input('gender', ''), 30);
        $bio = Validator::cleanString($req->input('bio', ''), 280);
        $avatarUrl = Validator::cleanString($req->input('avatar_url', $user['avatar_url']), 400);
        $birthMonth = $req->input('birth_month') !== null && $req->input('birth_month') !== '' ? (int)$req->input('birth_month') : null;
        $birthYear = $req->input('birth_year') !== null && $req->input('birth_year') !== '' ? (int)$req->input('birth_year') : null;
        $tags = Validator::sanitizeArrayOfStrings($req->input('tags', []), 10, 30);
        $preferredTags = Validator::sanitizeArrayOfStrings($req->input('preferred_tags', []), 12, 30);

        if (!Validator::isValidUsername($username) || in_array($username, $this->reservedUsernames, true)) {
            Response::error('Invalid or reserved username', 422);
        }
        if ($username !== $user['username']) {
            $exists = $this->db->queryOne('SELECT id FROM users WHERE username = ? AND id != ?', [$username, $user['id']]);
            if ($exists !== null) {
                Response::error('Username is already taken', 409);
            }
        }
        if ($birthMonth !== null && ($birthMonth < 1 || $birthMonth > 12)) {
            Response::error('Birth month must be between 1 and 12', 422);
        }
        $maxYear = (int)gmdate('Y') - 13;
        if ($birthYear !== null && ($birthYear < 1920 || $birthYear > $maxYear)) {
            Response::error('Please provide a valid birth year', 422);
        }
        if (!Validator::isValidUrl($avatarUrl)) {
            Response::error('Invalid avatar URL', 422);
        }

        $displayName = trim($firstName . ' ' . $lastName);
        if ($displayName === '') {
            $displayName = $user['display_name'] ?: $username;
        }

        $this->db->execute(
            'UPDATE users SET username = ?, first_name = ?, last_name = ?, display_name = ?, creator_role = ?, birth_month = ?, birth_year = ?, gender = ?, bio = ?, avatar_url = ?, tags = ?, preferred_tags = ?, onboarding_completed = 1, updated_at = ? WHERE id = ?',
            [
                $username,
                $firstName,
                $lastName,
                $displayName,
                $creatorRole ?: 'Creator',
                $birthMonth,
                $birthYear,
                $gender,
                $bio,
                $avatarUrl,
                json_encode(array_values(array_unique(array_map('strtolower', $tags)))),
                json_encode(array_values(array_unique(array_map('strtolower', $preferredTags)))),
                TursoClient::now(),
                $user['id'],
            ]
        );

        Response::success(['user' => $this->fetchSafeUser($user['id'])]);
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
        $unreadMsgs = $this->db->queryOne(
            'SELECT COUNT(*) AS cnt FROM messages WHERE recipient_id = ? AND is_read = 0',
            [$user['id']]
        );
        $user['oauth_providers'] = $linked;
        $user['unread_notifications'] = (int)($unread['cnt'] ?? 0);
        $user['unread_messages'] = (int)($unreadMsgs['cnt'] ?? 0);
        Response::success(['user' => $user]);
    }

    public function sessions(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $currentRefresh = Validator::cleanString($req->queryParam('refresh_token', ''), 200);
        $currentHash = $currentRefresh !== '' ? hash('sha256', $currentRefresh) : '';
        $now = TursoClient::now();

        $rows = $this->db->query(
            'SELECT id, token_hash, device_name, ip_address, last_used_at, created_at, expires_at FROM refresh_tokens WHERE user_id = ? AND revoked = 0 AND expires_at > ? ORDER BY created_at DESC LIMIT 30',
            [$user['id'], $now]
        );

        $sessions = [];
        foreach ($rows as $r) {
            $sessions[] = [
                'id' => $r['id'],
                'device_name' => $r['device_name'] ?: 'Web Browser',
                'ip_address' => $r['ip_address'] ?: 'Unknown',
                'last_used_at' => $r['last_used_at'] ?: $r['created_at'],
                'created_at' => $r['created_at'],
                'is_current' => $currentHash !== '' && hash_equals((string)$r['token_hash'], $currentHash),
            ];
        }

        Response::success(['sessions' => $sessions]);
    }

    public function revokeSession(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $sessionId = (string)($req->params['id'] ?? '');
        $this->db->execute(
            'UPDATE refresh_tokens SET revoked = 1 WHERE id = ? AND user_id = ?',
            [$sessionId, $user['id']]
        );
        Response::success(['revoked' => true]);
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

    public function deleteAccount(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $password = (string)$req->input('password', '');
        $confirm = (string)$req->input('confirm', '');

        $row = $this->db->queryOne('SELECT password_hash FROM users WHERE id = ?', [$user['id']]);
        if (!empty($row['password_hash'])) {
            if (!password_verify($password, (string)$row['password_hash'])) {
                Response::error('Incorrect password confirmation', 403);
            }
        } elseif ($confirm !== 'DELETE') {
            Response::error('Type DELETE to confirm account deletion', 422);
        }

        $this->db->execute('DELETE FROM users WHERE id = ?', [$user['id']]);
        Response::success(['deleted' => true]);
    }

    public function issueSessionTokens(array $user): array
    {
        $accessToken = $this->jwt->createAccessToken($user);
        $rawRefresh = bin2hex(random_bytes(32));
        $refreshHash = hash('sha256', $rawRefresh);
        $now = TursoClient::now();
        $expiresAt = gmdate('Y-m-d\TH:i:s\Z', time() + (int)$this->config['jwt']['refresh_ttl']);
        $meta = $this->clientDeviceMeta();

        $this->db->execute(
            'INSERT INTO refresh_tokens (id, user_id, token_hash, device_name, ip_address, user_agent, last_used_at, expires_at, revoked, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, 0, ?)',
            [TursoClient::uuid(), $user['id'], $refreshHash, $meta['device'], $meta['ip'], $meta['ua'], $now, $expiresAt, $now]
        );

        return [
            'access_token' => $accessToken,
            'refresh_token' => $rawRefresh,
        ];
    }

    public function notifyLogin(string $userId): void
    {
        $meta = $this->clientDeviceMeta();
        $this->db->execute(
            'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, NULL, ?, ?, ?, ?, ?)',
            [
                TursoClient::uuid(),
                $userId,
                'security',
                'user',
                $userId,
                'New sign-in detected from ' . $meta['device'] . ' (' . $meta['ip'] . ')',
                TursoClient::now(),
            ]
        );
    }

    public function fetchSafeUser(string $userId): ?array
    {
        $user = $this->db->queryOne(
            'SELECT id, username, email, first_name, last_name, display_name, bio, creator_role, birth_month, birth_year, gender, tags, preferred_tags, status_text, status_duration, status_expires_at, e2e_public_key, onboarding_completed, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$userId]
        );
        if ($user === null) {
            return null;
        }
        $user['tags'] = json_decode((string)($user['tags'] ?? '[]'), true) ?: [];
        $user['preferred_tags'] = json_decode((string)($user['preferred_tags'] ?? '[]'), true) ?: [];
        if (!empty($user['status_expires_at']) && strtotime((string)$user['status_expires_at']) < time()) {
            $user['status_text'] = '';
            $user['status_expires_at'] = null;
        }
        return $user;
    }

    private function clientDeviceMeta(): array
    {
        $ua = substr((string)($_SERVER['HTTP_USER_AGENT'] ?? 'Unknown'), 0, 240);
        $ip = (string)($_SERVER['HTTP_X_FORWARDED_FOR'] ?? $_SERVER['REMOTE_ADDR'] ?? 'Unknown');
        if (str_contains($ip, ',')) {
            $ip = trim(explode(',', $ip)[0]);
        }

        $browser = 'Browser';
        if (str_contains($ua, 'Edg')) $browser = 'Edge';
        elseif (str_contains($ua, 'Chrome')) $browser = 'Chrome';
        elseif (str_contains($ua, 'Firefox')) $browser = 'Firefox';
        elseif (str_contains($ua, 'Safari')) $browser = 'Safari';

        $os = 'Device';
        if (str_contains($ua, 'iPhone') || str_contains($ua, 'iPad')) $os = 'iOS';
        elseif (str_contains($ua, 'Android')) $os = 'Android';
        elseif (str_contains($ua, 'Windows')) $os = 'Windows';
        elseif (str_contains($ua, 'Mac OS')) $os = 'macOS';
        elseif (str_contains($ua, 'Linux')) $os = 'Linux';

        return [
            'device' => $browser . ' on ' . $os,
            'ip' => substr($ip, 0, 64),
            'ua' => $ua,
        ];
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
        $isNewAccount = false;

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
                $isNewAccount = true;
                $targetUserId = TursoClient::uuid();
                $username = $this->generateUniqueUsername($profile['username'] ?: $profile['name']);
                $email = !empty($profile['email']) ? strtolower($profile['email']) : null;
                $displayName = Validator::cleanString($profile['name'] ?: $username, 50);
                $parts = preg_split('/\s+/', $displayName, 2);

                $this->db->batch([
                    [
                        'sql' => 'INSERT INTO users (id, username, email, first_name, last_name, display_name, bio, avatar_url, creator_role, onboarding_completed, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, 0, ?, ?)',
                        'params' => [
                            $targetUserId,
                            $username,
                            $email,
                            $parts[0] ?? '',
                            $parts[1] ?? '',
                            $displayName,
                            Validator::cleanString($profile['bio'] ?? '', 280),
                            Validator::cleanString($profile['avatar'] ?? '', 400),
                            'Creator',
                            $now,
                            $now,
                        ],
                    ],
                    [
                        'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, NULL, ?, ?, ?, ?, ?)',
                        'params' => [
                            TursoClient::uuid(),
                            $targetUserId,
                            'system',
                            'user',
                            $targetUserId,
                            'Welcome to Flinch, ' . $displayName . '! Finish setting up your creator profile.',
                            $now,
                        ],
                    ],
                ]);
            }

            $this->db->execute(
                'INSERT INTO oauth_accounts (id, user_id, provider, provider_user_id, provider_username, access_token, created_at) VALUES (?, ?, ?, ?, ?, ?, ?)',
                [TursoClient::uuid(), $targetUserId, $provider, $profile['id'], $profile['username'], $tokenData['access_token'], $now]
            );
        }

        $user = $this->auth->fetchSafeUser($targetUserId);
        $tokens = $this->auth->issueSessionTokens($user);
        if (!$isNewAccount) {
            $this->auth->notifyLogin($targetUserId);
        }

        $dest = ((int)($user['onboarding_completed'] ?? 0) === 0) ? '/onboarding' : '/';
        $fragment = http_build_query([
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'provider' => $provider,
        ]);
        Response::redirect(rtrim($this->config['app_url'], '/') . $dest . '#oauth=' . $fragment);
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
        Response::redirect(rtrim($this->config['app_url'], '/') . '/login#oauth_error=' . urlencode($errorCode));
    }
}
```

#### `htdocs/api/controllers/UserController.php`
```php
<?php
declare(strict_types=1);

class UserController
{
    private array $reservedUsernames = [
        'login', 'register', 'onboarding', 'settings', 'messages', 'explore',
        'showcase', 'notifications', 'bookmarks', 'studio', 'terms', 'privacy',
        'api', 'uploads', 'assets', 'admin', 'profile', 'health', 'index',
    ];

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
            $where[] = '(username LIKE ? OR display_name LIKE ? OR bio LIKE ? OR creator_role LIKE ? OR tags LIKE ?)';
            $like = '%' . $q . '%';
            array_push($params, $like, $like, $like, $like, $like);
        }

        $params[] = $limit;
        $params[] = $offset;

        $sql = 'SELECT id, username, first_name, last_name, display_name, bio, creator_role, tags, status_text, status_expires_at, avatar_url, banner_url, is_verified, verification_tier, followers_count, following_count, posts_count, projects_count FROM users WHERE ' . implode(' AND ', $where) . ' ORDER BY is_verified DESC, followers_count DESC LIMIT ? OFFSET ?';
        $creators = $this->db->query($sql, $params);

        foreach ($creators as &$c) {
            $c['tags'] = json_decode((string)($c['tags'] ?? '[]'), true) ?: [];
            if (!empty($c['status_expires_at']) && strtotime((string)$c['status_expires_at']) < time()) {
                $c['status_text'] = '';
                $c['status_expires_at'] = null;
            }
        }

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
            'SELECT id, username, first_name, last_name, display_name, bio, creator_role, birth_month, birth_year, gender, tags, status_text, status_duration, status_expires_at, e2e_public_key, avatar_url, banner_url, website_url, location, is_verified, verification_tier, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE username = ?',
            [$username]
        );
        if ($creator === null) {
            Response::error('Creator not found', 404);
        }

        $creator['tags'] = json_decode((string)($creator['tags'] ?? '[]'), true) ?: [];
        if (!empty($creator['status_expires_at']) && strtotime((string)$creator['status_expires_at']) < time()) {
            $creator['status_text'] = '';
            $creator['status_expires_at'] = null;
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

        $username = strtolower(Validator::cleanString($req->input('username', $user['username']), 24));
        $firstName = Validator::cleanString($req->input('first_name', $user['first_name']), 40);
        $lastName = Validator::cleanString($req->input('last_name', $user['last_name']), 40);
        $displayName = Validator::cleanString($req->input('display_name', $user['display_name']), 50);
        $bio = Validator::cleanString($req->input('bio', $user['bio']), 280);
        $creatorRole = Validator::cleanString($req->input('creator_role', $user['creator_role']), 40);
        $gender = Validator::cleanString($req->input('gender', $user['gender'] ?? ''), 30);
        $birthMonth = $req->input('birth_month', $user['birth_month']);
        $birthYear = $req->input('birth_year', $user['birth_year']);
        $avatarUrl = Validator::cleanString($req->input('avatar_url', $user['avatar_url']), 400);
        $bannerUrl = Validator::cleanString($req->input('banner_url', $user['banner_url']), 400);
        $websiteUrl = Validator::cleanString($req->input('website_url', $user['website_url']), 200);
        $location = Validator::cleanString($req->input('location', $user['location']), 80);

        if (!Validator::isValidUsername($username) || in_array($username, $this->reservedUsernames, true)) {
            Response::error('Invalid or reserved username', 422);
        }
        if ($username !== $user['username']) {
            $dup = $this->db->queryOne('SELECT id FROM users WHERE username = ? AND id != ?', [$username, $user['id']]);
            if ($dup !== null) {
                Response::error('Username is already taken', 409);
            }
        }

        if ($displayName === '') {
            $displayName = trim($firstName . ' ' . $lastName) ?: $username;
        }
        if (!Validator::isValidUrl($avatarUrl) || !Validator::isValidUrl($bannerUrl) || !Validator::isValidUrl($websiteUrl)) {
            Response::error('One or more URLs are invalid', 422);
        }

        $bm = ($birthMonth !== null && $birthMonth !== '') ? (int)$birthMonth : null;
        $by = ($birthYear !== null && $birthYear !== '') ? (int)$birthYear : null;
        if ($bm !== null && ($bm < 1 || $bm > 12)) {
            Response::error('Birth month must be between 1 and 12', 422);
        }
        $maxYear = (int)gmdate('Y') - 13;
        if ($by !== null && ($by < 1920 || $by > $maxYear)) {
            Response::error('Invalid birth year', 422);
        }

        $tags = $req->input('tags') !== null
            ? array_values(array_unique(array_map('strtolower', Validator::sanitizeArrayOfStrings($req->input('tags'), 10, 30))))
            : ($user['tags'] ?? []);
        $preferredTags = $req->input('preferred_tags') !== null
            ? array_values(array_unique(array_map('strtolower', Validator::sanitizeArrayOfStrings($req->input('preferred_tags'), 12, 30))))
            : ($user['preferred_tags'] ?? []);

        $this->db->execute(
            'UPDATE users SET username = ?, first_name = ?, last_name = ?, display_name = ?, bio = ?, creator_role = ?, birth_month = ?, birth_year = ?, gender = ?, tags = ?, preferred_tags = ?, avatar_url = ?, banner_url = ?, website_url = ?, location = ?, updated_at = ? WHERE id = ?',
            [
                $username,
                $firstName,
                $lastName,
                $displayName,
                $bio,
                $creatorRole,
                $bm,
                $by,
                $gender,
                json_encode($tags),
                json_encode($preferredTags),
                $avatarUrl,
                $bannerUrl,
                $websiteUrl,
                $location,
                TursoClient::now(),
                $user['id'],
            ]
        );

        $updated = $this->db->queryOne(
            'SELECT id, username, email, first_name, last_name, display_name, bio, creator_role, birth_month, birth_year, gender, tags, preferred_tags, status_text, status_duration, status_expires_at, e2e_public_key, onboarding_completed, avatar_url, banner_url, website_url, location, is_verified, verification_tier, role, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE id = ?',
            [$user['id']]
        );
        $updated['tags'] = json_decode((string)($updated['tags'] ?? '[]'), true) ?: [];
        $updated['preferred_tags'] = json_decode((string)($updated['preferred_tags'] ?? '[]'), true) ?: [];

        Response::success(['user' => $updated]);
    }

    public function updateStatus(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $statusText = Validator::cleanString($req->input('status_text', ''), 120);
        $duration = (string)$req->input('status_duration', '1d');

        if (!in_array($duration, ['1d', '2d', '7d', 'never'], true)) {
            $duration = '1d';
        }

        $expiresAt = null;
        if ($statusText !== '' && $duration !== 'never') {
            $seconds = match ($duration) {
                '2d' => 172800,
                '7d' => 604800,
                default => 86400,
            };
            $expiresAt = gmdate('Y-m-d\TH:i:s\Z', time() + $seconds);
        }

        $this->db->execute(
            'UPDATE users SET status_text = ?, status_duration = ?, status_expires_at = ?, updated_at = ? WHERE id = ?',
            [$statusText, $duration, $expiresAt, TursoClient::now(), $user['id']]
        );

        Response::success([
            'status_text' => $statusText,
            'status_duration' => $duration,
            'status_expires_at' => $expiresAt,
        ]);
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
        $tag = strtolower(Validator::cleanString($req->queryParam('tag', ''), 30));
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
        } elseif ($tab === 'tags' && $req->user !== null && !empty($req->user['preferred_tags'])) {
            $pref = array_slice($req->user['preferred_tags'], 0, 8);
            $ph = implode(',', array_fill(0, count($pref), '?'));
            $where[] = 'EXISTS (SELECT 1 FROM json_each(p.tags) WHERE lower(value) IN (' . $ph . '))';
            foreach ($pref as $pt) {
                $params[] = strtolower($pt);
            }
        }

        if ($category !== '' && strtolower($category) !== 'all') {
            $where[] = 'p.category = ?';
            $params[] = $category;
        }
        if ($tag !== '') {
            $where[] = 'EXISTS (SELECT 1 FROM json_each(p.tags) WHERE lower(value) = ?)';
            $params[] = $tag;
        }

        $orderClause = 'p.created_at DESC';
        $orderParams = [];
        if ($tab === 'for-you' && $req->user !== null && !empty($req->user['preferred_tags'])) {
            $pref = array_slice($req->user['preferred_tags'], 0, 8);
            $ph = implode(',', array_fill(0, count($pref), '?'));
            $orderClause = 'EXISTS (SELECT 1 FROM json_each(p.tags) WHERE lower(value) IN (' . $ph . ')) DESC, p.created_at DESC';
            foreach ($pref as $pt) {
                $orderParams[] = strtolower($pt);
            }
        }

        $allParams = array_merge($params, $orderParams, [$limit, $offset]);

        $sql = 'SELECT p.*, u.username, u.display_name, u.avatar_url, u.creator_role, u.status_text, u.status_expires_at, u.is_verified, u.verification_tier, pr.title AS project_title, pr.slug AS project_slug, pr.cover_url AS project_cover, pr.discipline AS project_discipline FROM posts p JOIN users u ON u.id = p.user_id LEFT JOIN projects pr ON pr.id = p.project_id WHERE ' . implode(' AND ', $where) . ' ORDER BY ' . $orderClause . ' LIMIT ? OFFSET ?';
        $posts = $this->db->query($sql, $allParams);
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

        $content = Validator::cleanString($req->input('content', ''), 1500);
        $category = Validator::cleanString($req->input('category', 'Update'), 40);
        $projectId = $req->input('project_id');
        $parentId = $req->input('parent_id');
        $mediaUrls = Validator::sanitizeArrayOfStrings($req->input('media_urls', []), 6, 400);
        $explicitTags = Validator::sanitizeArrayOfStrings($req->input('tags', []), 8, 30);

        if ($content === '' && empty($mediaUrls)) {
            Response::error('Post content or media is required', 422);
        }

        foreach ($mediaUrls as $mUrl) {
            if (!Validator::isValidUrl($mUrl)) {
                Response::error('Invalid media URL provided', 422);
            }
        }

        $extractedTags = [];
        if (preg_match_all('/#([a-zA-Z0-9_]{2,28})/', $content, $tagMatches)) {
            $extractedTags = $tagMatches[1];
        }
        $mergedTags = array_values(array_unique(array_map('strtolower', array_merge($explicitTags, $extractedTags))));
        $mergedTags = array_slice($mergedTags, 0, 10);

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
                'sql' => 'INSERT INTO posts (id, user_id, project_id, parent_id, content, media_urls, tags, category, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [$postId, $user['id'], $projectId, $parentId, $content, json_encode($mediaUrls), json_encode($mergedTags), $category, $now, $now],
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
                        $user['display_name'] . ' replied to your post',
                        $now,
                    ],
                ];
            }
        } else {
            $stmts[] = [
                'sql' => "INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) SELECT lower(hex(randomblob(4)) || '-' || hex(randomblob(2)) || '-4' || substr(hex(randomblob(2)),2) || '-' || substr('89ab', abs(random()) % 4 + 1, 1) || substr(hex(randomblob(2)),2) || '-' || hex(randomblob(6))), follower_id, ?, 'new_post', 'post', ?, ?, ? FROM follows WHERE following_id = ?",
                'params' => [
                    $user['id'],
                    $postId,
                    $user['display_name'] . ' shared a new update',
                    $now,
                    $user['id'],
                ],
            ];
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
                $r['tags'] = json_decode((string)($r['tags'] ?? '[]'), true) ?: [];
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
            $p['tags'] = json_decode((string)($p['tags'] ?? '[]'), true) ?: [];
            if (!empty($p['status_expires_at']) && strtotime((string)$p['status_expires_at']) < time()) {
                $p['status_text'] = '';
            }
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
        $tag = strtolower(Validator::cleanString($req->queryParam('tag', ''), 30));

        if (mb_strlen($q) >= 2) {
            $kw = strtolower($q);
            $tags = $req->user['preferred_tags'] ?? [];
            $this->db->execute(
                'INSERT INTO search_logs (id, keyword, hits, tags, last_searched_at) VALUES (?, ?, 1, ?, ?) ON CONFLICT(keyword) DO UPDATE SET hits = hits + 1, last_searched_at = excluded.last_searched_at',
                [TursoClient::uuid(), $kw, json_encode($tags), TursoClient::now()]
            );
        }

        $like = '%' . $q . '%';

        $creatorsSql = 'SELECT id, username, display_name, bio, creator_role, tags, avatar_url, is_verified, verification_tier, followers_count FROM users WHERE 1=1';
        $creatorsParams = [];
        if ($q !== '') {
            $creatorsSql .= ' AND (username LIKE ? OR display_name LIKE ? OR creator_role LIKE ? OR bio LIKE ? OR tags LIKE ?)';
            array_push($creatorsParams, $like, $like, $like, $like, $like);
        }
        if ($discipline !== '' && strtolower($discipline) !== 'all') {
            $creatorsSql .= ' AND creator_role = ?';
            $creatorsParams[] = $discipline;
        }
        if ($tag !== '') {
            $creatorsSql .= ' AND EXISTS (SELECT 1 FROM json_each(tags) WHERE lower(value) = ?)';
            $creatorsParams[] = $tag;
        }
        $creatorsSql .= ' ORDER BY is_verified DESC, followers_count DESC LIMIT 12';
        $creators = $this->db->query($creatorsSql, $creatorsParams);
        foreach ($creators as &$c) {
            $c['tags'] = json_decode((string)($c['tags'] ?? '[]'), true) ?: [];
        }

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
            $postsSql .= ' AND (p.content LIKE ? OR p.category LIKE ? OR p.tags LIKE ?)';
            array_push($postsParams, $like, $like, $like);
        }
        if ($tag !== '') {
            $postsSql .= ' AND EXISTS (SELECT 1 FROM json_each(p.tags) WHERE lower(value) = ?)';
            $postsParams[] = $tag;
        }
        $postsSql .= ' ORDER BY p.likes_count DESC, p.created_at DESC LIMIT 15';
        $posts = $this->db->query($postsSql, $postsParams);
        foreach ($posts as &$p) {
            $p['media_urls'] = json_decode((string)$p['media_urls'], true) ?: [];
            $p['tags'] = json_decode((string)($p['tags'] ?? '[]'), true) ?: [];
        }

        $trendingTags = $this->db->query(
            'SELECT lower(j.value) AS tag, COUNT(*) AS count FROM posts p, json_each(p.tags) j GROUP BY lower(j.value) ORDER BY count DESC LIMIT 12'
        );

        Response::success([
            'creators' => $creators,
            'projects' => $projects,
            'posts' => $posts,
            'trending_tags' => $trendingTags,
        ]);
    }

    public function suggestions(Request $req): void
    {
        $q = strtolower(Validator::cleanString($req->queryParam('q', ''), 60));
        $prefs = $req->user['preferred_tags'] ?? [];
        $role = strtolower((string)($req->user['creator_role'] ?? ''));

        $params = [];
        $where = '1=1';
        if ($q !== '') {
            $where = 'keyword LIKE ?';
            $params[] = '%' . $q . '%';
        }

        $rows = $this->db->query(
            'SELECT keyword, hits, tags FROM search_logs WHERE ' . $where . ' ORDER BY hits DESC, last_searched_at DESC LIMIT 40',
            $params
        );

        $scored = [];
        foreach ($rows as $row) {
            $kw = (string)$row['keyword'];
            $logTags = json_decode((string)($row['tags'] ?? '[]'), true) ?: [];
            $score = (int)$row['hits'];
            foreach ($prefs as $pt) {
                $lpt = strtolower((string)$pt);
                if (str_contains($kw, $lpt) || in_array($lpt, $logTags, true)) {
                    $score += 50;
                }
            }
            if ($role !== '' && $role !== 'creator' && str_contains($kw, $role)) {
                $score += 30;
            }
            $scored[] = ['keyword' => $kw, 'hits' => (int)$row['hits'], 'score' => $score];
        }

        if (empty($scored) && !empty($prefs)) {
            foreach (array_slice($prefs, 0, 6) as $pt) {
                if ($q === '' || str_contains(strtolower((string)$pt), $q)) {
                    $scored[] = ['keyword' => strtolower((string)$pt), 'hits' => 1, 'score' => 50];
                }
            }
        }

        usort($scored, static fn($a, $b) => $b['score'] <=> $a['score']);
        $top = array_slice($scored, 0, 8);

        Response::success(['suggestions' => $top]);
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
            'image/jpeg' => ['ext' => 'jpg', 'kind' => 'image'],
            'image/png' => ['ext' => 'png', 'kind' => 'image'],
            'image/webp' => ['ext' => 'webp', 'kind' => 'image'],
            'image/gif' => ['ext' => 'gif', 'kind' => 'image'],
            'video/mp4' => ['ext' => 'mp4', 'kind' => 'video'],
            'video/webm' => ['ext' => 'webm', 'kind' => 'video'],
            'video/quicktime' => ['ext' => 'mov', 'kind' => 'video'],
        ];

        if (!isset($allowed[$mime])) {
            Response::error('Only JPG, PNG, WEBP, GIF images and MP4, WEBM, MOV videos are allowed', 422);
        }

        $subDir = gmdate('Ym');
        $targetDir = rtrim($this->config['uploads']['dir'], '/') . '/' . $subDir;
        if (!is_dir($targetDir) && !mkdir($targetDir, 0755, true) && !is_dir($targetDir)) {
            Response::error('Failed to prepare upload directory', 500);
        }

        $filename = bin2hex(random_bytes(16)) . '.' . $allowed[$mime]['ext'];
        $destPath = $targetDir . '/' . $filename;

        if (!move_uploaded_file($file['tmp_name'], $destPath)) {
            Response::error('Failed to save uploaded file', 500);
        }

        $url = rtrim($this->config['uploads']['base_url'], '/') . '/' . $subDir . '/' . $filename;
        Response::success([
            'url' => $url,
            'mime' => $mime,
            'media_type' => $allowed[$mime]['kind'],
        ], 201);
    }
}
```

#### `htdocs/api/controllers/MessageController.php`
```php
<?php
declare(strict_types=1);

class MessageController
{
    public function __construct(private TursoClient $db) {}

    public function saveKeys(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $pubKey = (string)$req->input('public_key', '');
        $backup = (string)$req->input('key_backup', $user['e2e_key_backup'] ?? '');

        $decoded = json_decode($pubKey, true);
        if (!is_array($decoded) || empty($decoded['kty']) || empty($decoded['x'])) {
            Response::error('Valid ECDH JWK public key is required', 422);
        }

        $this->db->execute(
            'UPDATE users SET e2e_public_key = ?, e2e_key_backup = ?, updated_at = ? WHERE id = ?',
            [$pubKey, substr($backup, 0, 4000), TursoClient::now(), $user['id']]
        );
        Response::success(['saved' => true]);
    }

    public function getBackup(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $row = $this->db->queryOne('SELECT e2e_public_key, e2e_key_backup FROM users WHERE id = ?', [$user['id']]);
        Response::success([
            'public_key' => $row['e2e_public_key'] ?? '',
            'key_backup' => $row['e2e_key_backup'] ?? '',
        ]);
    }

    public function conversations(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $uid = $user['id'];

        $rows = $this->db->query(
            'SELECT m.*, u.id AS peer_id, u.username AS peer_username, u.display_name AS peer_name, u.avatar_url AS peer_avatar, u.creator_role AS peer_role, u.is_verified AS peer_verified, u.verification_tier AS peer_tier, u.e2e_public_key AS peer_public_key FROM messages m JOIN users u ON u.id = CASE WHEN m.sender_id = ? THEN m.recipient_id ELSE m.sender_id END WHERE m.sender_id = ? OR m.recipient_id = ? ORDER BY m.created_at DESC LIMIT 200',
            [$uid, $uid, $uid]
        );

        $convMap = [];
        foreach ($rows as $r) {
            $pid = (string)$r['peer_id'];
            if (!isset($convMap[$pid])) {
                $convMap[$pid] = [
                    'peer' => [
                        'id' => $pid,
                        'username' => $r['peer_username'],
                        'display_name' => $r['peer_name'],
                        'avatar_url' => $r['peer_avatar'],
                        'creator_role' => $r['peer_role'],
                        'is_verified' => $r['peer_verified'],
                        'verification_tier' => $r['peer_tier'],
                        'e2e_public_key' => $r['peer_public_key'],
                    ],
                    'last_message' => [
                        'id' => $r['id'],
                        'sender_id' => $r['sender_id'],
                        'ciphertext' => $r['ciphertext'],
                        'iv' => $r['iv'],
                        'sender_public_key' => $r['sender_public_key'],
                        'recipient_public_key' => $r['recipient_public_key'],
                        'created_at' => $r['created_at'],
                    ],
                    'unread_count' => 0,
                ];
            }
            if ($r['recipient_id'] === $uid && (int)$r['is_read'] === 0) {
                $convMap[$pid]['unread_count'] += 1;
            }
        }

        Response::success(['conversations' => array_values($convMap)]);
    }

    public function thread(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $peerUsername = strtolower((string)($req->params['username'] ?? ''));

        $peer = $this->db->queryOne(
            'SELECT id, username, display_name, avatar_url, creator_role, is_verified, verification_tier, e2e_public_key FROM users WHERE username = ?',
            [$peerUsername]
        );
        if ($peer === null) {
            Response::error('Creator not found', 404);
        }

        $since = Validator::cleanString($req->queryParam('since', ''), 40);
        $params = [$user['id'], $peer['id'], $peer['id'], $user['id']];
        $sinceSql = '';
        if ($since !== '') {
            $sinceSql = ' AND created_at > ?';
            $params[] = $since;
        }

        $messages = $this->db->query(
            'SELECT id, sender_id, recipient_id, ciphertext, iv, sender_public_key, recipient_public_key, is_read, created_at FROM messages WHERE ((sender_id = ? AND recipient_id = ?) OR (sender_id = ? AND recipient_id = ?))' . $sinceSql . ' ORDER BY created_at ASC LIMIT 120',
            $params
        );

        $this->db->execute(
            'UPDATE messages SET is_read = 1 WHERE sender_id = ? AND recipient_id = ? AND is_read = 0',
            [$peer['id'], $user['id']]
        );

        Response::success([
            'peer' => $peer,
            'messages' => $messages,
        ]);
    }

    public function send(Request $req): void
    {
        $user = AuthMiddleware::requireAuth($req);
        $recipientId = Validator::cleanString($req->input('recipient_id', ''), 64);
        $ciphertext = (string)$req->input('ciphertext', '');
        $iv = (string)$req->input('iv', '');
        $senderPubKey = (string)$req->input('sender_public_key', '');
        $recipientPubKey = (string)$req->input('recipient_public_key', '');

        if ($recipientId === '' || $ciphertext === '' || $iv === '' || $senderPubKey === '' || $recipientPubKey === '') {
            Response::error('Encrypted message payload fields are required', 422);
        }
        if ($recipientId === $user['id']) {
            Response::error('Cannot send private message to yourself', 422);
        }

        $recipient = $this->db->queryOne('SELECT id FROM users WHERE id = ?', [$recipientId]);
        if ($recipient === null) {
            Response::error('Recipient not found', 404);
        }

        $msgId = TursoClient::uuid();
        $now = TursoClient::now();

        $this->db->batch([
            [
                'sql' => 'INSERT INTO messages (id, sender_id, recipient_id, ciphertext, iv, sender_public_key, recipient_public_key, is_read, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, 0, ?)',
                'params' => [$msgId, $user['id'], $recipientId, $ciphertext, $iv, $senderPubKey, $recipientPubKey, $now],
            ],
            [
                'sql' => 'INSERT INTO notifications (id, user_id, actor_id, type, entity_type, entity_id, message, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
                'params' => [
                    TursoClient::uuid(),
                    $recipientId,
                    $user['id'],
                    'message',
                    'user',
                    $user['username'],
                    $user['display_name'] . ' sent you an encrypted message',
                    $now,
                ],
            ],
        ]);

        $msg = $this->db->queryOne(
            'SELECT id, sender_id, recipient_id, ciphertext, iv, sender_public_key, recipient_public_key, is_read, created_at FROM messages WHERE id = ?',
            [$msgId]
        );
        Response::success(['message' => $msg], 201);
    }
}
```

#### `htdocs/api/index.php`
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
require_once __DIR__ . '/controllers/MessageController.php';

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
$messageCtrl = new MessageController($db);

$router = new Router();

$router->add('GET', '/health', static fn() => Response::success(['status' => 'healthy', 'service' => 'flinch-api']));

$router->add('GET', '/auth/check-username', [$authCtrl, 'checkUsername']);
$router->add('POST', '/auth/register', [$authCtrl, 'register']);
$router->add('POST', '/auth/login', [$authCtrl, 'login']);
$router->add('POST', '/auth/onboarding', [$authCtrl, 'completeOnboarding']);
$router->add('POST', '/auth/refresh', [$authCtrl, 'refresh']);
$router->add('POST', '/auth/logout', [$authCtrl, 'logout']);
$router->add('GET', '/auth/me', [$authCtrl, 'me']);
$router->add('GET', '/auth/sessions', [$authCtrl, 'sessions']);
$router->add('DELETE', '/auth/sessions/{id}', [$authCtrl, 'revokeSession']);
$router->add('POST', '/auth/password', [$authCtrl, 'changePassword']);
$router->add('DELETE', '/auth/account', [$authCtrl, 'deleteAccount']);

$router->add('GET', '/oauth/{provider}/redirect', [$oauthCtrl, 'redirect']);
$router->add('GET', '/oauth/{provider}/callback', [$oauthCtrl, 'callback']);
$router->add('POST', '/oauth/{provider}/unlink', [$oauthCtrl, 'unlink']);

$router->add('GET', '/creators', [$userCtrl, 'listCreators']);
$router->add('PATCH', '/creators/me', [$userCtrl, 'updateProfile']);
$router->add('PATCH', '/creators/me/status', [$userCtrl, 'updateStatus']);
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
$router->add('GET', '/explore/suggestions', [$exploreCtrl, 'suggestions']);
$router->add('POST', '/uploads', [$uploadCtrl, 'upload']);

$router->add('PUT', '/messages/keys', [$messageCtrl, 'saveKeys']);
$router->add('GET', '/messages/backup', [$messageCtrl, 'getBackup']);
$router->add('GET', '/messages/conversations', [$messageCtrl, 'conversations']);
$router->add('GET', '/messages/thread/{username}', [$messageCtrl, 'thread']);
$router->add('POST', '/messages', [$messageCtrl, 'send']);

$router->dispatch($request);
```

---

### 4. Dynamic SEO Profile Page (`htdocs/profile.php`)

#### `htdocs/profile.php`
```php
<?php
declare(strict_types=1);

$config = require __DIR__ . '/api/config/config.php';
require_once __DIR__ . '/api/core/TursoClient.php';

$username = strtolower(trim((string)($_GET['username'] ?? '')));
$db = new TursoClient($config['turso']['url'], $config['turso']['auth_token']);

$creator = null;
if ($username !== '') {
    $creator = $db->queryOne(
        'SELECT id, username, first_name, last_name, display_name, bio, creator_role, tags, status_text, status_expires_at, avatar_url, banner_url, website_url, location, is_verified, verification_tier, followers_count, following_count, posts_count, projects_count, created_at FROM users WHERE username = ?',
        [$username]
    );
}

$appUrl = rtrim($config['app_url'], '/');
$esc = static fn(mixed $v): string => htmlspecialchars((string)($v ?? ''), ENT_QUOTES | ENT_HTML5, 'UTF-8');

if ($creator === null) {
    http_response_code(404);
    ?>
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creator Not Found — Flinch</title>
    <meta name="robots" content="noindex">
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-white dark:bg-black text-zinc-900 dark:text-zinc-100 font-['DM_Sans'] min-h-screen flex items-center justify-center p-6">
    <div class="text-center space-y-4">
        <div class="text-5xl font-bold">@<?= $esc($username) ?></div>
        <p class="text-zinc-500">This creator profile does not exist on Flinch.</p>
        <a href="/" class="inline-block px-5 py-2.5 rounded-full bg-sky-500 text-white font-semibold text-sm">Return Home</a>
    </div>
</body>
</html>
    <?php
    exit;
}

$tags = json_decode((string)($creator['tags'] ?? '[]'), true) ?: [];
$activeStatus = '';
if (!empty($creator['status_text']) && (empty($creator['status_expires_at']) || strtotime((string)$creator['status_expires_at']) > time())) {
    $activeStatus = (string)$creator['status_text'];
}

$canonical = $appUrl . '/@' . $creator['username'];
$title = $creator['display_name'] . ' (@' . $creator['username'] . ') — ' . $creator['creator_role'] . ' on Flinch';
$desc = $creator['bio'] !== ''
    ? $creator['bio']
    : ($creator['display_name'] . ' is a ' . $creator['creator_role'] . ' showcasing projects and updates on Flinch.');
$ogImage = $creator['banner_url'] ?: ($creator['avatar_url'] ?: ($appUrl . '/assets/og-default.png'));
if (str_starts_with($ogImage, '/')) {
    $ogImage = $appUrl . $ogImage;
}

$jsonLd = [
    '@context' => 'https://schema.org',
    '@type' => 'Person',
    'name' => $creator['display_name'],
    'alternateName' => '@' . $creator['username'],
    'jobTitle' => $creator['creator_role'],
    'description' => $desc,
    'url' => $canonical,
    'image' => $ogImage,
];
if (!empty($creator['website_url'])) {
    $jsonLd['sameAs'] = [$creator['website_url']];
}
?>
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $esc($title) ?></title>
    <meta name="description" content="<?= $esc($desc) ?>">
    <link rel="canonical" href="<?= $esc($canonical) ?>">
    <meta property="og:type" content="profile">
    <meta property="og:site_name" content="Flinch">
    <meta property="og:title" content="<?= $esc($title) ?>">
    <meta property="og:description" content="<?= $esc($desc) ?>">
    <meta property="og:image" content="<?= $esc($ogImage) ?>">
    <meta property="og:url" content="<?= $esc($canonical) ?>">
    <meta property="profile:username" content="<?= $esc($creator['username']) ?>">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="<?= $esc($title) ?>">
    <meta name="twitter:description" content="<?= $esc($desc) ?>">
    <meta name="twitter:image" content="<?= $esc($ogImage) ?>">
    <script type="application/ld+json"><?= json_encode($jsonLd, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) ?></script>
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
                    fontFamily: { sans: ['"DM Sans"', 'system-ui', 'sans-serif'] },
                    colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } }
                }
            }
        };
    </script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div id="shell-layout" class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 px-4 py-3 flex items-center gap-4">
                <a href="/" class="p-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-arrow-left text-xl"></i></a>
                <div>
                    <h1 class="font-bold text-base leading-tight"><?= $esc($creator['display_name']) ?></h1>
                    <p class="text-xs text-zinc-500"><?= (int)$creator['posts_count'] ?> updates · <?= (int)$creator['projects_count'] ?> projects</p>
                </div>
            </div>

            <div class="h-40 bg-gradient-to-r from-zinc-200 to-zinc-300 dark:from-zinc-900 dark:to-zinc-800">
                <?php if (!empty($creator['banner_url'])): ?>
                    <img src="<?= $esc($creator['banner_url']) ?>" alt="Banner" class="w-full h-full object-cover">
                <?php endif; ?>
            </div>

            <div class="px-4 pb-5 border-b border-zinc-200 dark:border-zinc-800">
                <div class="flex justify-between items-end -mt-12 mb-3">
                    <div class="ring-4 ring-white dark:ring-black rounded-full">
                        <?php if (!empty($creator['avatar_url'])): ?>
                            <img src="<?= $esc($creator['avatar_url']) ?>" alt="<?= $esc($creator['display_name']) ?>" class="w-24 h-24 rounded-full object-cover bg-zinc-200 dark:bg-zinc-800">
                        <?php else: ?>
                            <div class="w-24 h-24 rounded-full bg-flinch-500/20 text-flinch-500 text-3xl font-bold flex items-center justify-center"><?= $esc(strtoupper(substr($creator['display_name'], 0, 1))) ?></div>
                        <?php endif; ?>
                    </div>
                    <div id="profile-actions" class="flex items-center gap-2" data-creator-id="<?= $esc($creator['id']) ?>" data-username="<?= $esc($creator['username']) ?>"></div>
                </div>

                <div class="flex items-center gap-1.5 flex-wrap">
                    <h2 class="text-xl font-bold"><?= $esc($creator['display_name']) ?></h2>
                    <?php if ((int)$creator['is_verified'] === 1): ?>
                        <i class="ph-fill ph-seal-check text-flinch-500 text-lg" title="Verified <?= $esc($creator['verification_tier']) ?>"></i>
                    <?php endif; ?>
                    <span class="text-xs px-2.5 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400 font-medium"><?= $esc($creator['creator_role']) ?></span>
                </div>
                <div class="text-sm text-zinc-500">@<?= $esc($creator['username']) ?></div>

                <?php if ($activeStatus !== ''): ?>
                    <div class="mt-3 inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-flinch-500/10 border border-flinch-500/20 text-xs font-medium text-flinch-500">
                        <i class="ph ph-sparkle"></i>
                        <span><?= $esc($activeStatus) ?></span>
                    </div>
                <?php endif; ?>

                <?php if (!empty($creator['bio'])): ?>
                    <p class="mt-3 text-sm leading-relaxed"><?= $esc($creator['bio']) ?></p>
                <?php endif; ?>

                <?php if (!empty($tags)): ?>
                    <div class="flex flex-wrap gap-1.5 mt-3">
                        <?php foreach ($tags as $t): ?>
                            <a href="/explore?tag=<?= $esc(urlencode((string)$t)) ?>" class="text-xs px-2.5 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-600 dark:text-zinc-400 hover:text-flinch-500">#<?= $esc($t) ?></a>
                        <?php endforeach; ?>
                    </div>
                <?php endif; ?>

                <div class="flex flex-wrap gap-4 mt-3 text-xs text-zinc-500">
                    <?php if (!empty($creator['location'])): ?>
                        <span class="flex items-center gap-1"><i class="ph ph-map-pin"></i><?= $esc($creator['location']) ?></span>
                    <?php endif; ?>
                    <?php if (!empty($creator['website_url'])): ?>
                        <a href="<?= $esc($creator['website_url']) ?>" target="_blank" rel="noopener" class="flex items-center gap-1 text-flinch-500 hover:underline"><i class="ph ph-link"></i><?= $esc($creator['website_url']) ?></a>
                    <?php endif; ?>
                </div>

                <div class="flex gap-5 mt-3 text-sm">
                    <span><strong><?= (int)$creator['following_count'] ?></strong> <span class="text-zinc-500">Following</span></span>
                    <span><strong><?= (int)$creator['followers_count'] ?></strong> <span class="text-zinc-500">Followers</span></span>
                    <span><strong><?= (int)$creator['projects_count'] ?></strong> <span class="text-zinc-500">Projects</span></span>
                </div>
            </div>

            <div class="flex border-b border-zinc-200 dark:border-zinc-800">
                <button id="tab-posts-btn" onclick="ProfilePage.switchTab('posts')" class="flex-1 py-3 text-sm font-semibold border-b-2 border-flinch-500">Updates</button>
                <button id="tab-projects-btn" onclick="ProfilePage.switchTab('projects')" class="flex-1 py-3 text-sm font-semibold text-zinc-500">Portfolio</button>
            </div>

            <div id="profile-feed-container"></div>
        </main>
        <div id="shell-right"></div>
    </div>

    <div id="toast-root" class="fixed bottom-5 right-5 z-50 space-y-2"></div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const ProfilePage = {
            username: <?= json_encode($creator['username']) ?>,
            creatorId: <?= json_encode($creator['id']) ?>,
            async init() {
                await FlinchShell.boot('profile');
                this.renderActions();
                this.switchTab('posts');
            },
            async renderActions() {
                const box = document.getElementById('profile-actions');
                if (FlinchShell.state.user && FlinchShell.state.user.id === this.creatorId) {
                    box.innerHTML = '<a href="/settings" class="px-4 py-1.5 rounded-full border border-zinc-300 dark:border-zinc-700 text-sm font-semibold hover:bg-zinc-100 dark:hover:bg-zinc-900">Edit Profile</a>';
                    return;
                }
                let following = false;
                try {
                    const data = await FlinchShell.api(`/creators/${encodeURIComponent(this.username)}`);
                    following = !!data.creator.is_following;
                } catch (e) {}
                box.innerHTML = `
                    <a href="/messages?to=${encodeURIComponent(this.username)}" class="p-2 rounded-full border border-zinc-300 dark:border-zinc-700 hover:bg-zinc-100 dark:hover:bg-zinc-900" title="Encrypted Message"><i class="ph ph-lock-simple text-lg"></i></a>
                    <button id="follow-btn" onclick="ProfilePage.toggleFollow()" class="px-4 py-1.5 rounded-full text-sm font-semibold ${following ? 'border border-zinc-300 dark:border-zinc-700' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}">${following ? 'Following' : 'Follow'}</button>`;
            },
            async toggleFollow() {
                if (!FlinchShell.state.user) { window.location.href = '/login'; return; }
                const res = await FlinchShell.api(`/interactions/follow/${this.creatorId}`, { method: 'POST' });
                const btn = document.getElementById('follow-btn');
                btn.textContent = res.following ? 'Following' : 'Follow';
                btn.className = `px-4 py-1.5 rounded-full text-sm font-semibold ${res.following ? 'border border-zinc-300 dark:border-zinc-700' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}`;
            },
            async switchTab(tab) {
                const pBtn = document.getElementById('tab-posts-btn');
                const prBtn = document.getElementById('tab-projects-btn');
                pBtn.className = `flex-1 py-3 text-sm font-semibold ${tab === 'posts' ? 'border-b-2 border-flinch-500' : 'text-zinc-500'}`;
                prBtn.className = `flex-1 py-3 text-sm font-semibold ${tab === 'projects' ? 'border-b-2 border-flinch-500' : 'text-zinc-500'}`;
                const box = document.getElementById('profile-feed-container');
                box.innerHTML = FlinchShell.skeletonPostsHtml(3);
                if (tab === 'posts') {
                    const data = await FlinchShell.api(`/posts?username=${encodeURIComponent(this.username)}`);
                    box.innerHTML = data.posts.length ? data.posts.map(FlinchShell.renderPostCard).join('') : '<div class="p-10 text-center text-sm text-zinc-500">No updates posted yet.</div>';
                } else {
                    const data = await FlinchShell.api(`/projects?username=${encodeURIComponent(this.username)}`);
                    box.innerHTML = data.projects.length ? `<div class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-4">${data.projects.map(FlinchShell.renderProjectCard).join('')}</div>` : '<div class="p-10 text-center text-sm text-zinc-500">No projects published yet.</div>';
                }
            }
        };
        document.addEventListener('DOMContentLoaded', () => ProfilePage.init());
    </script>
</body>
</html>
```

---

### 5. Shared Frontend Shell (`htdocs/assets/js/shell.js`)

#### `htdocs/assets/js/shell.js`
```javascript
const FlinchShell = (() => {
    const API_BASE = '/api';
    const state = {
        user: null,
        accessToken: localStorage.getItem('flinch_access_token') || '',
        refreshToken: localStorage.getItem('flinch_refresh_token') || '',
        unreadCount: 0,
        unreadMsgs: 0,
        sseSource: null,
        pollTimer: null,
        lastNotifTs: new Date().toISOString(),
        searchTimer: null,
    };

    function initTheme() {
        const saved = localStorage.getItem('flinch_theme') || 'dark';
        document.documentElement.classList.toggle('dark', saved === 'dark');
    }

    function toggleTheme() {
        const isDark = document.documentElement.classList.toggle('dark');
        localStorage.setItem('flinch_theme', isDark ? 'dark' : 'light');
        const icon = document.getElementById('theme-icon');
        if (icon) icon.className = isDark ? 'ph ph-sun text-xl' : 'ph ph-moon text-xl';
    }

    function toast(msg, isError = false) {
        let root = document.getElementById('toast-root');
        if (!root) {
            root = document.createElement('div');
            root.id = 'toast-root';
            root.className = 'fixed bottom-5 right-5 z-50 space-y-2';
            document.body.appendChild(root);
        }
        const el = document.createElement('div');
        el.className = `px-4 py-2.5 rounded-xl text-sm font-medium shadow-lg ${isError ? 'bg-red-600 text-white' : 'bg-zinc-900 dark:bg-white text-white dark:text-black'}`;
        el.textContent = msg;
        root.appendChild(el);
        setTimeout(() => el.remove(), 3500);
    }

    function esc(str) {
        return String(str ?? '')
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    function formatRichText(text) {
        let s = esc(text);
        s = s.replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>');
        s = s.replace(/\*(.+?)\*/g, '<em>$1</em>');
        s = s.replace(/`([^`]+)`/g, '<code class="px-1.5 py-0.5 rounded bg-zinc-100 dark:bg-zinc-900 text-xs font-mono">$1</code>');
        s = s.replace(/(https?:\/\/[^\s<]+)/g, '<a href="$1" target="_blank" rel="noopener" class="text-flinch-500 hover:underline break-all">$1</a>');
        s = s.replace(/#([a-zA-Z0-9_]{2,28})/g, '<a href="/explore?tag=$1" class="text-flinch-500 hover:underline">#$1</a>');
        s = s.replace(/@([a-zA-Z0-9_]{3,24})/g, '<a href="/@$1" class="text-flinch-500 hover:underline">@$1</a>');
        return s;
    }

    function verifiedBadge(isVerified, tier) {
        if (!isVerified) return '';
        const color = tier === 'studio' ? 'text-amber-500' : tier === 'notable' ? 'text-purple-500' : 'text-flinch-500';
        return `<i class="ph-fill ph-seal-check ${color} text-base inline-block align-middle ml-1" title="Verified ${esc(tier || 'creator')}"></i>`;
    }

    function avatarHtml(url, name, size = 'w-10 h-10') {
        if (url) {
            return `<img src="${esc(url)}" alt="${esc(name)}" class="${size} rounded-full object-cover bg-zinc-200 dark:bg-zinc-800 shrink-0">`;
        }
        const initial = esc((name || 'C').charAt(0).toUpperCase());
        return `<div class="${size} rounded-full bg-flinch-500/20 text-flinch-500 font-bold flex items-center justify-center shrink-0">${initial}</div>`;
    }

    function isVideoUrl(url) {
        return /\.(mp4|webm|mov)(\?.*)?$/i.test(String(url || ''));
    }

    function skeletonPostsHtml(count = 4) {
        return Array.from({ length: count }).map(() => `
            <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 animate-pulse flex gap-3">
                <div class="w-10 h-10 rounded-full bg-zinc-200 dark:bg-zinc-800 shrink-0"></div>
                <div class="flex-1 space-y-2.5">
                    <div class="flex gap-2">
                        <div class="h-3.5 w-28 bg-zinc-200 dark:bg-zinc-800 rounded"></div>
                        <div class="h-3.5 w-20 bg-zinc-200 dark:bg-zinc-800 rounded"></div>
                    </div>
                    <div class="h-3.5 w-full bg-zinc-200 dark:bg-zinc-800 rounded"></div>
                    <div class="h-3.5 w-4/5 bg-zinc-200 dark:bg-zinc-800 rounded"></div>
                    <div class="h-32 w-full bg-zinc-200 dark:bg-zinc-800 rounded-2xl"></div>
                </div>
            </div>`).join('');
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
        if (state.sseSource) state.sseSource.close();
        if (state.pollTimer) clearInterval(state.pollTimer);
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
            const ok = await attemptRefresh();
            if (ok) return api(path, options, false);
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
        } catch (e) {}
        clearSession();
        return false;
    }

    function parseOAuthCallbackHash() {
        const hash = window.location.hash || '';
        if (hash.startsWith('#oauth=')) {
            const params = new URLSearchParams(hash.slice(7));
            const access = params.get('access_token');
            const refresh = params.get('refresh_token');
            if (access && refresh) setTokens(access, refresh);
            history.replaceState(null, '', window.location.pathname);
        } else if (hash.startsWith('#oauth_error=')) {
            toast(`OAuth error: ${decodeURIComponent(hash.slice(13))}`, true);
            history.replaceState(null, '', window.location.pathname);
        }
    }

    async function ensureE2EKey() {
        if (!state.user || !window.crypto?.subtle) return;
        const privKeyName = `flinch_e2e_priv_${state.user.id}`;
        const pubKeyName = `flinch_e2e_pub_${state.user.id}`;
        if (!localStorage.getItem(privKeyName) || !state.user.e2e_public_key) {
            try {
                const kp = await crypto.subtle.generateKey({ name: 'ECDH', namedCurve: 'P-256' }, true, ['deriveKey']);
                const privJwk = await crypto.subtle.exportKey('jwk', kp.privateKey);
                const pubJwk = await crypto.subtle.exportKey('jwk', kp.publicKey);
                const pubStr = JSON.stringify(pubJwk);
                localStorage.setItem(privKeyName, JSON.stringify(privJwk));
                localStorage.setItem(pubKeyName, pubStr);
                await api('/messages/keys', { method: 'PUT', body: JSON.stringify({ public_key: pubStr }) });
                state.user.e2e_public_key = pubStr;
            } catch (e) {}
        }
    }

    async function loadSession() {
        if (!state.accessToken) return;
        try {
            const data = await api('/auth/me');
            state.user = data.user;
            state.unreadCount = data.user.unread_notifications || 0;
            state.unreadMsgs = data.user.unread_messages || 0;
            ensureE2EKey();
            startNotificationStream();
        } catch (e) {
            clearSession();
        }
    }

    function startNotificationStream() {
        if (!state.accessToken) return;
        if (typeof EventSource !== 'undefined') {
            const url = `${API_BASE}/notifications/stream?token=${encodeURIComponent(state.accessToken)}&since=${encodeURIComponent(state.lastNotifTs)}`;
            const es = new EventSource(url);
            es.addEventListener('notification', (ev) => {
                const n = JSON.parse(ev.data);
                state.lastNotifTs = n.created_at || state.lastNotifTs;
                state.unreadCount += 1;
                updateBadges();
                toast(n.message);
            });
            es.onerror = () => {
                if (es.readyState === EventSource.CLOSED && !state.pollTimer) startPollingFallback();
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
                updateBadges();
                if (data.notifications?.length) {
                    state.lastNotifTs = data.notifications[0].created_at;
                    toast(data.notifications[0].message);
                }
            } catch (e) {}
        }, 12000);
    }

    function updateBadges() {
        const nBadge = document.getElementById('notif-badge');
        if (nBadge) {
            nBadge.textContent = state.unreadCount > 99 ? '99+' : String(state.unreadCount);
            nBadge.classList.toggle('hidden', state.unreadCount <= 0);
        }
        const mBadge = document.getElementById('msg-badge');
        if (mBadge) {
            mBadge.textContent = state.unreadMsgs > 99 ? '99+' : String(state.unreadMsgs);
            mBadge.classList.toggle('hidden', state.unreadMsgs <= 0);
        }
    }

    function renderShell(activeNav) {
        const navSlot = document.getElementById('shell-nav');
        const rightSlot = document.getElementById('shell-right');
        const isDark = document.documentElement.classList.contains('dark');
        const profileHref = state.user ? `/@${esc(state.user.username)}` : '/login';

        if (navSlot) {
            const links = [
                { key: 'home', href: '/', icon: 'ph-house', label: 'Feed' },
                { key: 'explore', href: '/explore', icon: 'ph-compass', label: 'Explore' },
                { key: 'showcase', href: '/showcase', icon: 'ph-squares-four', label: 'Showcase' },
                { key: 'notifications', href: '/notifications', icon: 'ph-bell', label: 'Notifications', badge: 'notif-badge' },
                { key: 'messages', href: '/messages', icon: 'ph-chat-teardrop-dots', label: 'Messages', badge: 'msg-badge' },
                { key: 'bookmarks', href: '/bookmarks', icon: 'ph-bookmark-simple', label: 'Bookmarks' },
                { key: 'studio', href: '/studio', icon: 'ph-chart-line-up', label: 'Studio' },
                { key: 'profile', href: profileHref, icon: 'ph-user', label: 'Profile' },
                { key: 'settings', href: '/settings', icon: 'ph-gear', label: 'Settings' },
            ];

            navSlot.outerHTML = `
                <aside class="w-20 xl:w-64 sticky top-0 h-screen border-r border-zinc-200 dark:border-zinc-800 px-3 xl:px-5 py-4 flex flex-col justify-between shrink-0">
                    <div class="space-y-1">
                        <a href="/" class="flex items-center gap-3 px-3 py-2.5 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition">
                            <div class="w-8 h-8 rounded-lg bg-zinc-900 dark:bg-white text-white dark:text-black flex items-center justify-center font-bold text-lg">F</div>
                            <span class="hidden xl:inline font-bold text-xl tracking-tight">Flinch</span>
                        </a>
                        <nav class="space-y-0.5 pt-2">
                            ${links.map((l) => `
                                <a href="${l.href}" class="w-full flex items-center gap-4 px-3.5 py-2.5 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition relative ${activeNav === l.key ? 'font-bold' : ''}">
                                    <i class="ph ${l.icon} text-2xl"></i>
                                    ${l.badge ? `<span id="${l.badge}" class="hidden absolute left-7 top-2 bg-flinch-500 text-white text-[10px] font-bold px-1.5 py-0.5 rounded-full">0</span>` : ''}
                                    <span class="hidden xl:inline text-[16px]">${l.label}</span>
                                </a>`).join('')}
                        </nav>
                        <a href="/studio#new-project" class="mt-3 w-full bg-flinch-500 hover:bg-flinch-600 text-white font-semibold py-2.5 px-4 rounded-full flex items-center justify-center gap-2 transition text-sm">
                            <i class="ph ph-plus-circle text-lg"></i>
                            <span class="hidden xl:inline">New Project</span>
                        </a>
                    </div>
                    <div class="space-y-2">
                        <button onclick="FlinchShell.toggleTheme()" class="w-full flex items-center gap-4 px-3.5 py-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900 transition text-zinc-600 dark:text-zinc-400">
                            <i id="theme-icon" class="ph ${isDark ? 'ph-sun' : 'ph-moon'} text-xl"></i>
                            <span class="hidden xl:inline text-sm font-medium">Theme</span>
                        </button>
                        ${state.user ? `
                            <div class="flex items-center justify-between gap-2 p-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900">
                                <a href="/@${esc(state.user.username)}" class="flex items-center gap-2.5 min-w-0">
                                    ${avatarHtml(state.user.avatar_url, state.user.display_name, 'w-9 h-9')}
                                    <div class="hidden xl:block truncate">
                                        <div class="text-sm font-bold truncate">${esc(state.user.display_name)}${verifiedBadge(state.user.is_verified, state.user.verification_tier)}</div>
                                        <div class="text-xs text-zinc-500 truncate">@${esc(state.user.username)}</div>
                                    </div>
                                </a>
                                <button onclick="FlinchShell.logout()" title="Sign out" class="hidden xl:inline-flex p-1.5 text-zinc-400 hover:text-red-500"><i class="ph ph-sign-out text-lg"></i></button>
                            </div>` : `
                            <a href="/login" class="w-full flex items-center justify-center gap-2 py-2.5 px-3 rounded-full border border-zinc-300 dark:border-zinc-700 hover:bg-zinc-100 dark:hover:bg-zinc-900 text-sm font-semibold">
                                <i class="ph ph-sign-in text-lg"></i>
                                <span class="hidden xl:inline">Sign in</span>
                            </a>`}
                    </div>
                </aside>`;
        }

        if (rightSlot) {
            rightSlot.outerHTML = `
                <aside class="hidden lg:block w-80 xl:w-96 px-6 py-4 sticky top-0 h-screen overflow-y-auto space-y-5 shrink-0">
                    <div class="relative">
                        <i class="ph ph-magnifying-glass absolute left-4 top-3.5 text-zinc-400"></i>
                        <input id="shell-search-input" type="text" autocomplete="off" placeholder="Search creators, tags, projects..." class="w-full bg-zinc-100 dark:bg-zinc-900 rounded-full pl-11 pr-4 py-2.5 text-sm outline-none focus:ring-2 focus:ring-flinch-500">
                        <div id="shell-search-suggestions" class="hidden absolute left-0 right-0 mt-1.5 bg-white dark:bg-zinc-950 border border-zinc-200 dark:border-zinc-800 rounded-2xl shadow-xl overflow-hidden z-30"></div>
                    </div>
                    ${!state.user ? `
                        <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 space-y-3">
                            <h3 class="font-bold text-base">Join Flinch Creators</h3>
                            <p class="text-xs text-zinc-500">Showcase work, share updates, and message creators securely.</p>
                            <div class="flex gap-2">
                                <a href="/login" class="flex-1 text-center py-2 rounded-full bg-zinc-900 dark:bg-white text-white dark:text-black text-xs font-semibold">Sign in</a>
                                <a href="/register" class="flex-1 text-center py-2 rounded-full border border-zinc-300 dark:border-zinc-700 text-xs font-semibold">Register</a>
                            </div>
                        </div>` : ''}
                    <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4">
                        <h3 class="font-bold text-base mb-3">Rising Creators</h3>
                        <div id="shell-rising-creators" class="space-y-3 text-sm text-zinc-500">Loading...</div>
                    </div>
                    <div class="text-[11px] text-zinc-500 flex flex-wrap gap-3 px-2">
                        <a href="/terms" class="hover:underline">Terms of Service</a>
                        <a href="/privacy" class="hover:underline">Privacy Policy</a>
                        <span>&copy; 2026 Flinch</span>
                    </div>
                </aside>`;
            bindSearchInput();
            loadRisingCreators();
        }
        updateBadges();
    }

    function bindSearchInput() {
        const input = document.getElementById('shell-search-input');
        const box = document.getElementById('shell-search-suggestions');
        if (!input || !box) return;

        const fetchSug = async (q) => {
            try {
                const data = await api(`/explore/suggestions?q=${encodeURIComponent(q)}`);
                if (!data.suggestions.length) {
                    box.classList.add('hidden');
                    return;
                }
                box.innerHTML = data.suggestions.map((s) => `
                    <a href="/explore?q=${encodeURIComponent(s.keyword)}" class="flex items-center justify-between px-4 py-2.5 text-sm hover:bg-zinc-100 dark:hover:bg-zinc-900">
                        <span class="flex items-center gap-2"><i class="ph ph-magnifying-glass text-zinc-400"></i>${esc(s.keyword)}</span>
                        <span class="text-[11px] text-zinc-400">${s.hits}</span>
                    </a>`).join('');
                box.classList.remove('hidden');
            } catch (e) {}
        };

        input.addEventListener('focus', () => fetchSug(input.value.trim()));
        input.addEventListener('input', () => {
            clearTimeout(state.searchTimer);
            state.searchTimer = setTimeout(() => fetchSug(input.value.trim()), 200);
        });
        input.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && input.value.trim()) {
                window.location.href = `/explore?q=${encodeURIComponent(input.value.trim())}`;
            }
        });
        document.addEventListener('click', (e) => {
            if (!box.contains(e.target) && e.target !== input) box.classList.add('hidden');
        });
    }

    async function loadRisingCreators() {
        const el = document.getElementById('shell-rising-creators');
        if (!el) return;
        try {
            const data = await api('/creators?limit=4');
            el.innerHTML = data.creators.map((c) => `
                <div class="flex items-center justify-between gap-2">
                    <a href="/@${esc(c.username)}" class="flex items-center gap-2.5 min-w-0">
                        ${avatarHtml(c.avatar_url, c.display_name, 'w-9 h-9')}
                        <div class="min-w-0">
                            <div class="text-sm font-semibold truncate">${esc(c.display_name)}${verifiedBadge(c.is_verified, c.verification_tier)}</div>
                            <div class="text-xs text-zinc-500 truncate">@${esc(c.username)} · ${esc(c.creator_role)}</div>
                        </div>
                    </a>
                </div>`).join('') || '<div class="text-xs text-zinc-500">No creators yet.</div>';
        } catch (e) {
            el.innerHTML = '<div class="text-xs text-zinc-500">Unavailable</div>';
        }
    }

    function renderMediaBlock(urls) {
        if (!urls || !urls.length) return '';
        return `<div class="grid ${urls.length > 1 ? 'grid-cols-2' : 'grid-cols-1'} gap-2 mt-2.5">${urls.map((u) => {
            if (isVideoUrl(u)) {
                return `<video src="${esc(u)}" controls playsinline class="rounded-2xl max-h-96 w-full bg-black border border-zinc-200 dark:border-zinc-800"></video>`;
            }
            return `<img src="${esc(u)}" class="rounded-2xl max-h-80 w-full object-cover border border-zinc-200 dark:border-zinc-800">`;
        }).join('')}</div>`;
    }

    function renderPostCard(p) {
        const item = p.repost_of ? p.repost_of : p;
        const repostBanner = p.repost_of
            ? `<div class="text-xs text-zinc-500 flex items-center gap-1.5 mb-1.5"><i class="ph ph-repeat"></i> ${esc(p.display_name)} reposted</div>`
            : '';
        const tagsHtml = (item.tags || []).length
            ? `<div class="flex flex-wrap gap-1.5 mt-2">${item.tags.map((t) => `<a href="/explore?tag=${encodeURIComponent(t)}" class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-500 hover:text-flinch-500">#${esc(t)}</a>`).join('')}</div>`
            : '';

        return `
            <article class="p-4 border-b border-zinc-200 dark:border-zinc-800 hover:bg-zinc-50/70 dark:hover:bg-zinc-950/60 transition">
                ${repostBanner}
                <div class="flex gap-3">
                    <a href="/@${esc(item.username)}">${avatarHtml(item.avatar_url, item.display_name)}</a>
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center gap-1.5 flex-wrap">
                            <a href="/@${esc(item.username)}" class="font-bold text-sm hover:underline">${esc(item.display_name)}${verifiedBadge(item.is_verified, item.verification_tier)}</a>
                            <span class="text-xs text-zinc-500">@${esc(item.username)} · ${esc(item.creator_role)}</span>
                            <span class="text-[11px] px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-zinc-500">${esc(item.category)}</span>
                        </div>
                        ${item.status_text ? `<div class="text-[11px] text-flinch-500 mt-0.5"><i class="ph ph-sparkle"></i> ${esc(item.status_text)}</div>` : ''}
                        <div class="mt-1.5 text-[15px] leading-relaxed whitespace-pre-wrap break-words">${formatRichText(item.content)}</div>
                        ${renderMediaBlock(item.media_urls)}
                        ${tagsHtml}
                        <div class="flex items-center justify-between max-w-md mt-3 text-zinc-500 text-sm">
                            <button onclick="FlinchShell.openReplyPrompt('${item.id}')" class="flex items-center gap-1.5 hover:text-flinch-500"><i class="ph ph-chat-circle text-lg"></i><span>${item.replies_count || 0}</span></button>
                            <button onclick="FlinchShell.quickAction('repost', '${item.id}')" class="flex items-center gap-1.5 hover:text-emerald-500 ${item.is_reposted ? 'text-emerald-500' : ''}"><i class="ph ph-repeat text-lg"></i><span>${item.reposts_count || 0}</span></button>
                            <button onclick="FlinchShell.quickAction('like', '${item.id}', 'post')" class="flex items-center gap-1.5 hover:text-rose-500 ${item.is_liked ? 'text-rose-500' : ''}"><i class="${item.is_liked ? 'ph-fill' : 'ph'} ph-heart text-lg"></i><span>${item.likes_count || 0}</span></button>
                            <button onclick="FlinchShell.quickAction('bookmark', '${item.id}', 'post')" class="flex items-center gap-1.5 hover:text-flinch-500 ${item.is_bookmarked ? 'text-flinch-500' : ''}"><i class="${item.is_bookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple text-lg"></i></button>
                        </div>
                    </div>
                </div>
            </article>`;
    }

    function renderProjectCard(pr) {
        const cover = pr.cover_url
            ? `<img src="${esc(pr.cover_url)}" class="w-full h-44 object-cover bg-zinc-200 dark:bg-zinc-800">`
            : `<div class="w-full h-44 bg-gradient-to-br from-flinch-500/20 to-purple-500/20 flex items-center justify-center"><i class="ph ph-sparkle text-3xl text-flinch-500"></i></div>`;
        return `
            <div class="border border-zinc-200 dark:border-zinc-800 rounded-2xl overflow-hidden flex flex-col justify-between">
                <div>
                    <a href="/showcase?project=${encodeURIComponent(pr.slug)}" class="block">${cover}</a>
                    <div class="p-3.5">
                        <div class="flex justify-between text-xs text-zinc-500 mb-1">
                            <span>${esc(pr.discipline)}</span>
                            <span>${pr.views_count || 0} views</span>
                        </div>
                        <a href="/showcase?project=${encodeURIComponent(pr.slug)}" class="font-bold text-base hover:underline">${esc(pr.title)}</a>
                        <p class="text-xs text-zinc-500 mt-1 line-clamp-2">${esc(pr.summary)}</p>
                    </div>
                </div>
                <div class="px-3.5 pb-3.5 flex items-center justify-between pt-2 border-t border-zinc-100 dark:border-zinc-900">
                    <a href="/@${esc(pr.username)}" class="flex items-center gap-2 text-xs font-medium">
                        ${avatarHtml(pr.avatar_url, pr.display_name, 'w-6 h-6')}
                        <span>${esc(pr.display_name)}${verifiedBadge(pr.is_verified, pr.verification_tier)}</span>
                    </a>
                    <div class="flex items-center gap-3 text-xs text-zinc-500">
                        <button onclick="FlinchShell.quickAction('like', '${pr.id}', 'project')" class="flex items-center gap-1 ${pr.is_liked ? 'text-rose-500' : ''}"><i class="${pr.is_liked ? 'ph-fill' : 'ph'} ph-heart"></i>${pr.likes_count || 0}</button>
                        <button onclick="FlinchShell.quickAction('bookmark', '${pr.id}', 'project')" class="${pr.is_bookmarked ? 'text-flinch-500' : ''}"><i class="${pr.is_bookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple"></i></button>
                    </div>
                </div>
            </div>`;
    }

    async function quickAction(action, id, targetType = 'post') {
        if (!state.user) {
            window.location.href = '/login';
            return;
        }
        try {
            if (action === 'like') await api('/interactions/like', { method: 'POST', body: JSON.stringify({ target_type: targetType, target_id: id }) });
            if (action === 'bookmark') await api('/interactions/bookmark', { method: 'POST', body: JSON.stringify({ target_type: targetType, target_id: id }) });
            if (action === 'repost') await api(`/interactions/repost/${id}`, { method: 'POST' });
            window.dispatchEvent(new CustomEvent('flinch:refresh'));
        } catch (e) {
            toast(e.message, true);
        }
    }

    async function openReplyPrompt(postId) {
        if (!state.user) {
            window.location.href = '/login';
            return;
        }
        const reply = prompt('Write your reply:');
        if (!reply || !reply.trim()) return;
        try {
            await api('/posts', { method: 'POST', body: JSON.stringify({ content: reply.trim(), parent_id: postId, category: 'Reply' }) });
            toast('Reply posted');
            window.dispatchEvent(new CustomEvent('flinch:refresh'));
        } catch (e) {
            toast(e.message, true);
        }
    }

    function insertTextFormat(textarea, before, after = '') {
        if (!textarea) return;
        const start = textarea.selectionStart;
        const end = textarea.selectionEnd;
        const selected = textarea.value.slice(start, end);
        const replacement = before + selected + after;
        textarea.setRangeText(replacement, start, end, 'select');
        textarea.focus();
    }

    async function uploadFile(file) {
        const fd = new FormData();
        fd.append('file', file);
        return api('/uploads', { method: 'POST', body: fd });
    }

    function bindDropAndPaste(textarea, onUploaded) {
        if (!textarea) return;
        textarea.addEventListener('paste', async (e) => {
            const items = e.clipboardData?.items || [];
            for (const item of items) {
                if (item.kind === 'file' && (item.type.startsWith('image/') || item.type.startsWith('video/'))) {
                    e.preventDefault();
                    const file = item.getAsFile();
                    if (file) {
                        try {
                            toast('Uploading pasted media...');
                            const res = await uploadFile(file);
                            onUploaded(res);
                        } catch (err) {
                            toast(err.message, true);
                        }
                    }
                }
            }
        });
        textarea.addEventListener('dragover', (e) => {
            e.preventDefault();
            textarea.classList.add('ring-2', 'ring-flinch-500');
        });
        textarea.addEventListener('dragleave', () => {
            textarea.classList.remove('ring-2', 'ring-flinch-500');
        });
        textarea.addEventListener('drop', async (e) => {
            e.preventDefault();
            textarea.classList.remove('ring-2', 'ring-flinch-500');
            const files = e.dataTransfer?.files || [];
            for (const file of files) {
                if (file.type.startsWith('image/') || file.type.startsWith('video/')) {
                    try {
                        toast('Uploading dropped media...');
                        const res = await uploadFile(file);
                        onUploaded(res);
                    } catch (err) {
                        toast(err.message, true);
                    }
                }
            }
        });
    }

    async function logout() {
        try {
            await api('/auth/logout', { method: 'POST', body: JSON.stringify({ refresh_token: state.refreshToken }) });
        } catch (e) {}
        clearSession();
        window.location.href = '/login';
    }

    async function boot(activeNav, requireAuth = false, skipOnboardingRedirect = false) {
        initTheme();
        parseOAuthCallbackHash();
        await loadSession();
        if (requireAuth && !state.user) {
            window.location.href = '/login';
            return false;
        }
        if (!skipOnboardingRedirect && state.user && Number(state.user.onboarding_completed) === 0 && window.location.pathname !== '/onboarding') {
            window.location.href = '/onboarding';
            return false;
        }
        renderShell(activeNav);
        return true;
    }

    return {
        state,
        api,
        boot,
        toggleTheme,
        toast,
        esc,
        formatRichText,
        verifiedBadge,
        avatarHtml,
        skeletonPostsHtml,
        renderMediaBlock,
        renderPostCard,
        renderProjectCard,
        quickAction,
        openReplyPrompt,
        insertTextFormat,
        uploadFile,
        bindDropAndPaste,
        setTokens,
        clearSession,
        logout,
        isVideoUrl,
    };
})();
```

---

### 6. Updated Main Feed (`htdocs/index.html` & `htdocs/assets/js/app.js`)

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
                    fontFamily: { sans: ['"DM Sans"', 'system-ui', 'sans-serif'] },
                    colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } }
                }
            }
        };
    </script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 flex">
                <button data-tab="for-you" onclick="FeedPage.switchTab('for-you')" class="feed-tab flex-1 py-3.5 text-sm font-semibold border-b-2 border-flinch-500">For you</button>
                <button data-tab="following" onclick="FeedPage.switchTab('following')" class="feed-tab flex-1 py-3.5 text-sm font-semibold text-zinc-500">Following</button>
                <button data-tab="tags" onclick="FeedPage.switchTab('tags')" class="feed-tab flex-1 py-3.5 text-sm font-semibold text-zinc-500">My Tags</button>
            </div>
            <div id="composer-slot"></div>
            <div id="feed-list"></div>
        </main>
        <div id="shell-right"></div>
    </div>
    <div id="toast-root" class="fixed bottom-5 right-5 z-50 space-y-2"></div>
    <script src="/assets/js/shell.js"></script>
    <script src="/assets/js/app.js"></script>
</body>
</html>
```

#### `htdocs/assets/js/app.js`
```javascript
const FeedPage = (() => {
    let currentTab = 'for-you';
    let composerMedia = [];

    async function init() {
        await FlinchShell.boot('home');
        renderComposer();
        await loadFeed();
        window.addEventListener('flinch:refresh', loadFeed);
    }

    function renderComposer() {
        const slot = document.getElementById('composer-slot');
        const user = FlinchShell.state.user;
        if (!user) {
            slot.innerHTML = '';
            return;
        }
        slot.innerHTML = `
            <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 flex gap-3">
                ${FlinchShell.avatarHtml(user.avatar_url, user.display_name)}
                <div class="flex-1 space-y-2.5">
                    <textarea id="post-input" rows="3" placeholder="Share a studio update, paste/drop an image or video, use #tags..." class="w-full bg-transparent text-base outline-none resize-none placeholder:text-zinc-500 rounded-xl p-1"></textarea>
                    <div id="composer-media-preview" class="flex gap-2 flex-wrap"></div>
                    <div class="flex items-center justify-between flex-wrap gap-2 pt-2 border-t border-zinc-100 dark:border-zinc-900">
                        <div class="flex items-center gap-1 flex-wrap">
                            <button type="button" onclick="FeedPage.format('**','**')" title="Bold" class="p-1.5 rounded-lg hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-b text-lg"></i></button>
                            <button type="button" onclick="FeedPage.format('*','*')" title="Italic" class="p-1.5 rounded-lg hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-italic text-lg"></i></button>
                            <button type="button" onclick="FeedPage.format('\`','\`')" title="Code" class="p-1.5 rounded-lg hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-code text-lg"></i></button>
                            <button type="button" onclick="FeedPage.format(' #','')" title="Add Tag" class="p-1.5 rounded-lg hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-hash text-lg"></i></button>
                            <label title="Upload Image" class="cursor-pointer p-1.5 rounded-lg hover:bg-flinch-500/10 text-flinch-500">
                                <i class="ph ph-image text-lg"></i>
                                <input type="file" accept="image/*" class="hidden" onchange="FeedPage.handleUpload(this)">
                            </label>
                            <label title="Upload Video" class="cursor-pointer p-1.5 rounded-lg hover:bg-flinch-500/10 text-flinch-500">
                                <i class="ph ph-video-camera text-lg"></i>
                                <input type="file" accept="video/mp4,video/webm,video/quicktime" class="hidden" onchange="FeedPage.handleUpload(this)">
                            </label>
                            <select id="post-category" class="bg-zinc-100 dark:bg-zinc-900 text-xs rounded-full px-2.5 py-1 outline-none ml-1">
                                <option value="Update">Update</option>
                                <option value="WIP">WIP</option>
                                <option value="Launch">Launch</option>
                                <option value="Collab">Collab</option>
                            </select>
                        </div>
                        <button onclick="FeedPage.submitPost()" class="px-5 py-1.5 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white text-sm font-semibold">Post</button>
                    </div>
                </div>
            </div>`;

        const ta = document.getElementById('post-input');
        FlinchShell.bindDropAndPaste(ta, (res) => {
            composerMedia.push(res.url);
            renderMediaPreview();
        });
    }

    function format(before, after) {
        FlinchShell.insertTextFormat(document.getElementById('post-input'), before, after);
    }

    async function handleUpload(input) {
        if (!input.files || !input.files[0]) return;
        try {
            FlinchShell.toast('Uploading media...');
            const res = await FlinchShell.uploadFile(input.files[0]);
            composerMedia.push(res.url);
            renderMediaPreview();
        } catch (e) {
            FlinchShell.toast(e.message, true);
        }
        input.value = '';
    }

    function renderMediaPreview() {
        const box = document.getElementById('composer-media-preview');
        if (!box) return;
        box.innerHTML = composerMedia.map((u, idx) => {
            const media = FlinchShell.isVideoUrl(u)
                ? `<video src="${FlinchShell.esc(u)}" class="h-24 rounded-xl bg-black"></video>`
                : `<img src="${FlinchShell.esc(u)}" class="h-24 rounded-xl object-cover">`;
            return `<div class="relative">${media}<button onclick="FeedPage.removeMedia(${idx})" class="absolute -top-1.5 -right-1.5 w-5 h-5 rounded-full bg-black text-white text-xs flex items-center justify-center">&times;</button></div>`;
        }).join('');
    }

    function removeMedia(idx) {
        composerMedia.splice(idx, 1);
        renderMediaPreview();
    }

    async function submitPost() {
        const ta = document.getElementById('post-input');
        const category = document.getElementById('post-category').value;
        const content = (ta?.value || '').trim();
        if (!content && composerMedia.length === 0) return;

        try {
            await FlinchShell.api('/posts', {
                method: 'POST',
                body: JSON.stringify({ content, category, media_urls: composerMedia }),
            });
            ta.value = '';
            composerMedia = [];
            renderMediaPreview();
            FlinchShell.toast('Update published');
            await loadFeed();
        } catch (e) {
            FlinchShell.toast(e.message, true);
        }
    }

    function switchTab(tab) {
        if ((tab === 'following' || tab === 'tags') && !FlinchShell.state.user) {
            window.location.href = '/login';
            return;
        }
        currentTab = tab;
        document.querySelectorAll('.feed-tab').forEach((btn) => {
            const active = btn.dataset.tab === tab;
            btn.className = `feed-tab flex-1 py-3.5 text-sm font-semibold ${active ? 'border-b-2 border-flinch-500 text-zinc-900 dark:text-white' : 'text-zinc-500'}`;
        });
        loadFeed();
    }

    async function loadFeed() {
        const list = document.getElementById('feed-list');
        list.innerHTML = FlinchShell.skeletonPostsHtml(5);
        try {
            const data = await FlinchShell.api(`/posts?tab=${encodeURIComponent(currentTab)}`);
            list.innerHTML = data.posts.length
                ? data.posts.map(FlinchShell.renderPostCard).join('')
                : '<div class="p-10 text-center text-sm text-zinc-500">No updates match this feed yet.</div>';
        } catch (e) {
            list.innerHTML = `<div class="p-8 text-center text-sm text-red-500">${FlinchShell.esc(e.message)}</div>`;
        }
    }

    document.addEventListener('DOMContentLoaded', init);
    return { switchTab, format, handleUpload, removeMedia, submitPost };
})();
```

---

### 7. Dedicated Auth & Onboarding Pages

#### `htdocs/login.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign in — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white dark:bg-black text-zinc-900 dark:text-zinc-100 font-sans min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-md border border-zinc-200 dark:border-zinc-800 rounded-3xl p-8 space-y-6">
        <div class="flex items-center justify-between">
            <a href="/" class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-zinc-900 dark:bg-white text-white dark:text-black flex items-center justify-center font-bold text-lg">F</div>
                <span class="font-bold text-xl">Flinch</span>
            </a>
            <button onclick="FlinchShell.toggleTheme()" class="p-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900"><i id="theme-icon" class="ph ph-sun text-xl"></i></button>
        </div>

        <div>
            <h1 class="text-2xl font-bold">Welcome back, creator</h1>
            <p class="text-sm text-zinc-500 mt-1">Sign in to manage your portfolio, feed, and encrypted chats.</p>
        </div>

        <form id="login-form" class="space-y-3.5">
            <input name="identifier" required placeholder="Username or Email" class="w-full px-4 py-3 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none focus:ring-2 focus:ring-flinch-500">
            <input name="password" type="password" required placeholder="Password" class="w-full px-4 py-3 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none focus:ring-2 focus:ring-flinch-500">
            <button type="submit" class="w-full py-3 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white font-semibold text-sm transition">Sign in</button>
        </form>

        <div class="relative flex items-center justify-center">
            <div class="border-t border-zinc-200 dark:border-zinc-800 w-full"></div>
            <span class="bg-white dark:bg-black px-3 text-xs text-zinc-500">Or continue with</span>
            <div class="border-t border-zinc-200 dark:border-zinc-800 w-full"></div>
        </div>

        <div class="grid grid-cols-5 gap-2.5">
            <a href="/api/oauth/github/redirect" title="GitHub" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-github-logo text-xl"></i></a>
            <a href="/api/oauth/x/redirect" title="X" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-x-logo text-xl"></i></a>
            <a href="/api/oauth/tiktok/redirect" title="TikTok" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-tiktok-logo text-xl"></i></a>
            <a href="/api/oauth/google/redirect" title="Google" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-google-logo text-xl"></i></a>
            <a href="/api/oauth/facebook/redirect" title="Facebook" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-facebook-logo text-xl"></i></a>
        </div>

        <p class="text-center text-sm text-zinc-500">New to Flinch? <a href="/register" class="text-flinch-500 font-semibold hover:underline">Create an account</a></p>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', async () => {
            await FlinchShell.boot('login', false, true);
            if (FlinchShell.state.user) {
                window.location.href = Number(FlinchShell.state.user.onboarding_completed) === 0 ? '/onboarding' : '/';
                return;
            }
            document.getElementById('login-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const payload = Object.fromEntries(new FormData(e.target).entries());
                try {
                    const data = await FlinchShell.api('/auth/login', { method: 'POST', body: JSON.stringify(payload) });
                    FlinchShell.setTokens(data.access_token, data.refresh_token);
                    window.location.href = Number(data.user.onboarding_completed) === 0 ? '/onboarding' : '/';
                } catch (err) {
                    FlinchShell.toast(err.message, true);
                }
            });
        });
    </script>
</body>
</html>
```

#### `htdocs/register.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Account — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white dark:bg-black text-zinc-900 dark:text-zinc-100 font-sans min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-md border border-zinc-200 dark:border-zinc-800 rounded-3xl p-8 space-y-5">
        <div class="flex items-center justify-between">
            <a href="/" class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-zinc-900 dark:bg-white text-white dark:text-black flex items-center justify-center font-bold text-lg">F</div>
                <span class="font-bold text-xl">Flinch</span>
            </a>
            <button onclick="FlinchShell.toggleTheme()" class="p-2 rounded-full hover:bg-zinc-100 dark:hover:bg-zinc-900"><i id="theme-icon" class="ph ph-sun text-xl"></i></button>
        </div>

        <div>
            <h1 class="text-2xl font-bold">Join as a Creator</h1>
            <p class="text-sm text-zinc-500 mt-1">Create your identity, then personalize your portfolio in onboarding.</p>
        </div>

        <form id="register-form" class="space-y-3">
            <div class="grid grid-cols-2 gap-3">
                <input name="first_name" required placeholder="First Name" class="px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input name="last_name" required placeholder="Last Name" class="px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
            </div>
            <div>
                <div class="relative">
                    <span class="absolute left-3.5 top-2.5 text-zinc-400 text-sm">@</span>
                    <input id="reg-username" name="username" required placeholder="username" class="w-full pl-8 pr-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                </div>
                <div id="username-status" class="text-xs mt-1 px-1"></div>
            </div>
            <input name="email" type="email" required placeholder="Email address" class="w-full px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
            <input name="password" type="password" required minlength="8" placeholder="Password (min 8 characters)" class="w-full px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
            <button type="submit" class="w-full py-3 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white font-semibold text-sm transition">Continue to Onboarding</button>
        </form>

        <div class="grid grid-cols-5 gap-2.5 pt-2">
            <a href="/api/oauth/github/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-github-logo text-xl"></i></a>
            <a href="/api/oauth/x/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-x-logo text-xl"></i></a>
            <a href="/api/oauth/tiktok/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-tiktok-logo text-xl"></i></a>
            <a href="/api/oauth/google/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-google-logo text-xl"></i></a>
            <a href="/api/oauth/facebook/redirect" class="flex items-center justify-center py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 hover:bg-zinc-100 dark:hover:bg-zinc-900"><i class="ph ph-facebook-logo text-xl"></i></a>
        </div>

        <p class="text-xs text-center text-zinc-500">By registering, you agree to our <a href="/terms" class="underline">Terms</a> & <a href="/privacy" class="underline">Privacy Policy</a>.</p>
        <p class="text-center text-sm text-zinc-500">Already have an account? <a href="/login" class="text-flinch-500 font-semibold hover:underline">Sign in</a></p>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', async () => {
            await FlinchShell.boot('register', false, true);
            const uInput = document.getElementById('reg-username');
            const uStatus = document.getElementById('username-status');
            let timer;
            uInput.addEventListener('input', () => {
                clearTimeout(timer);
                const val = uInput.value.trim();
                if (!val) { uStatus.textContent = ''; return; }
                timer = setTimeout(async () => {
                    try {
                        const res = await FlinchShell.api(`/auth/check-username?username=${encodeURIComponent(val)}`);
                        uStatus.textContent = res.available ? 'Username is available' : (res.reason || 'Unavailable');
                        uStatus.className = `text-xs mt-1 px-1 ${res.available ? 'text-emerald-500' : 'text-red-500'}`;
                    } catch (e) {}
                }, 280);
            });

            document.getElementById('register-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const payload = Object.fromEntries(new FormData(e.target).entries());
                try {
                    const data = await FlinchShell.api('/auth/register', { method: 'POST', body: JSON.stringify(payload) });
                    FlinchShell.setTokens(data.access_token, data.refresh_token);
                    window.location.href = '/onboarding';
                } catch (err) {
                    FlinchShell.toast(err.message, true);
                }
            });
        });
    </script>
</body>
</html>
```

#### `htdocs/onboarding.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creator Onboarding — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white dark:bg-black text-zinc-900 dark:text-zinc-100 font-sans min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-xl border border-zinc-200 dark:border-zinc-800 rounded-3xl p-8 space-y-6">
        <div>
            <span class="text-xs font-semibold text-flinch-500 uppercase tracking-wider">Creator Setup</span>
            <h1 class="text-2xl font-bold mt-1">Personalize your Flinch identity</h1>
            <p class="text-sm text-zinc-500 mt-1">Set your name, handle, discipline, birth details, picture, and feed tags.</p>
        </div>

        <form id="onboarding-form" class="space-y-4">
            <div class="flex items-center gap-4">
                <img id="ob-avatar-preview" src="" class="w-16 h-16 rounded-full object-cover bg-zinc-200 dark:bg-zinc-800">
                <div class="space-y-1">
                    <label class="inline-block px-4 py-1.5 rounded-full border border-zinc-300 dark:border-zinc-700 text-xs font-semibold cursor-pointer hover:bg-zinc-100 dark:hover:bg-zinc-900">
                        Upload Picture
                        <input type="file" accept="image/*" class="hidden" onchange="uploadAvatar(this)">
                    </label>
                    <input type="hidden" name="avatar_url" id="ob-avatar-url">
                    <p class="text-xs text-zinc-500">JPG, PNG, or WEBP</p>
                </div>
            </div>

            <div class="grid grid-cols-2 gap-3">
                <input name="first_name" id="ob-first" required placeholder="First Name" class="px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <input name="last_name" id="ob-last" required placeholder="Last Name" class="px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
            </div>

            <div>
                <div class="relative">
                    <span class="absolute left-3.5 top-2.5 text-zinc-400 text-sm">@</span>
                    <input id="ob-username" name="username" required placeholder="username" class="w-full pl-8 pr-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                </div>
                <div id="ob-username-status" class="text-xs mt-1 px-1"></div>
            </div>

            <div class="grid grid-cols-3 gap-3">
                <select name="birth_month" required class="px-3 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <option value="">Birth Month</option>
                    <option value="1">January</option><option value="2">February</option><option value="3">March</option>
                    <option value="4">April</option><option value="5">May</option><option value="6">June</option>
                    <option value="7">July</option><option value="8">August</option><option value="9">September</option>
                    <option value="10">October</option><option value="11">November</option><option value="12">December</option>
                </select>
                <input name="birth_year" id="ob-year" type="number" min="1920" max="2013" required placeholder="Birth Year" class="px-3 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <select name="gender" required class="px-3 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                    <option value="">Gender</option>
                    <option value="Female">Female</option>
                    <option value="Male">Male</option>
                    <option value="Non-binary">Non-binary</option>
                    <option value="Prefer not to say">Prefer not to say</option>
                </select>
            </div>

            <select name="creator_role" class="w-full px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                <option value="Designer">Designer</option>
                <option value="Artist">Artist</option>
                <option value="Actor">Actor</option>
                <option value="Filmmaker">Filmmaker</option>
                <option value="3D Creator">3D Creator</option>
                <option value="Photographer">Photographer</option>
                <option value="Musician">Musician</option>
                <option value="Writer">Writer</option>
            </select>

            <textarea name="bio" rows="2" placeholder="Short creator bio..." class="w-full px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>

            <div>
                <label class="text-xs font-semibold text-zinc-500">Pick your feed & profile tags (comma separated)</label>
                <input name="tags_input" placeholder="e.g. uiux, branding, 3d, cinematography, acting" class="w-full mt-1 px-4 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
            </div>

            <button type="submit" class="w-full py-3 rounded-full bg-flinch-500 hover:bg-flinch-600 text-white font-semibold text-sm">Finish & Enter Flinch</button>
        </form>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        async function uploadAvatar(input) {
            if (!input.files?.[0]) return;
            try {
                const res = await FlinchShell.uploadFile(input.files[0]);
                document.getElementById('ob-avatar-url').value = res.url;
                document.getElementById('ob-avatar-preview').src = res.url;
            } catch (e) {
                FlinchShell.toast(e.message, true);
            }
        }
        document.addEventListener('DOMContentLoaded', async () => {
            const ok = await FlinchShell.boot('onboarding', true, true);
            if (!ok) return;
            const u = FlinchShell.state.user;
            document.getElementById('ob-first').value = u.first_name || '';
            document.getElementById('ob-last').value = u.last_name || '';
            document.getElementById('ob-username').value = u.username || '';
            document.getElementById('ob-avatar-url').value = u.avatar_url || '';
            if (u.avatar_url) document.getElementById('ob-avatar-preview').src = u.avatar_url;

            const uInput = document.getElementById('ob-username');
            const uStatus = document.getElementById('ob-username-status');
            let timer;
            uInput.addEventListener('input', () => {
                clearTimeout(timer);
                timer = setTimeout(async () => {
                    const res = await FlinchShell.api(`/auth/check-username?username=${encodeURIComponent(uInput.value.trim())}`);
                    uStatus.textContent = res.available ? 'Username available' : (res.reason || 'Unavailable');
                    uStatus.className = `text-xs mt-1 px-1 ${res.available ? 'text-emerald-500' : 'text-red-500'}`;
                }, 250);
            });

            document.getElementById('onboarding-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const raw = Object.fromEntries(new FormData(e.target).entries());
                const tagList = (raw.tags_input || '').split(',').map((s) => s.trim()).filter(Boolean);
                raw.tags = tagList;
                raw.preferred_tags = tagList;
                delete raw.tags_input;
                try {
                    await FlinchShell.api('/auth/onboarding', { method: 'POST', body: JSON.stringify(raw) });
                    window.location.href = '/';
                } catch (err) {
                    FlinchShell.toast(err.message, true);
                }
            });
        });
    </script>
</body>
</html>
```

---

### 8. Settings Page (`htdocs/settings.html`)

#### `htdocs/settings.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Settings & Security — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 max-w-2xl min-h-screen border-r border-zinc-200 dark:border-zinc-800 pb-16">
            <div class="sticky top-0 z-10 backdrop-blur bg-white/80 dark:bg-black/80 border-b border-zinc-200 dark:border-zinc-800 p-4 flex items-center justify-between">
                <h1 class="text-lg font-bold">Account & Security Settings</h1>
                <button onclick="FlinchShell.toggleTheme()" class="px-3.5 py-1.5 rounded-full border border-zinc-300 dark:border-zinc-700 text-xs font-semibold flex items-center gap-1.5">
                    <i class="ph ph-moon-stars"></i> Switch Theme
                </button>
            </div>

            <div class="p-5 space-y-8">
                <section class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-5 space-y-3">
                    <h2 class="font-bold text-base">Profile Status</h2>
                    <p class="text-xs text-zinc-500">Show a temporary or permanent status on your profile and updates.</p>
                    <form id="status-form" class="space-y-3">
                        <input name="status_text" id="st-text" placeholder="e.g. Open for 3D commissions this week" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <div class="flex items-center gap-3">
                            <select name="status_duration" id="st-duration" class="px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                                <option value="1d">Auto-delete in 1 day</option>
                                <option value="2d">Auto-delete in 2 days</option>
                                <option value="7d">Auto-delete in 1 week</option>
                                <option value="never">Never delete</option>
                            </select>
                            <button type="submit" class="px-5 py-2 rounded-full bg-flinch-500 text-white text-xs font-semibold">Save Status</button>
                        </div>
                    </form>
                </section>

                <section class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-5 space-y-4">
                    <h2 class="font-bold text-base">Account Details & Tags</h2>
                    <form id="account-form" class="space-y-3">
                        <div class="grid grid-cols-2 gap-3">
                            <input name="first_name" id="acc-first" placeholder="First Name" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <input name="last_name" id="acc-last" placeholder="Last Name" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        </div>
                        <div>
                            <input name="username" id="acc-username" placeholder="Username" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <div id="acc-username-status" class="text-xs mt-1"></div>
                        </div>
                        <div class="grid grid-cols-3 gap-3">
                            <input name="birth_month" id="acc-bm" type="number" min="1" max="12" placeholder="Birth Month" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <input name="birth_year" id="acc-by" type="number" min="1920" max="2013" placeholder="Birth Year" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                            <input name="gender" id="acc-gender" placeholder="Gender" class="px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        </div>
                        <input name="creator_role" id="acc-role" placeholder="Creator Role" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <textarea name="bio" id="acc-bio" rows="2" placeholder="Bio" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none"></textarea>
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <input name="avatar_url" id="acc-avatar" placeholder="Avatar URL" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-xs outline-none">
                                <input type="file" accept="image/*" onchange="SettingsPage.uploadMedia(this, 'acc-avatar')" class="text-[11px] text-zinc-500 mt-1">
                            </div>
                            <div>
                                <input name="banner_url" id="acc-banner" placeholder="Banner URL" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-xs outline-none">
                                <input type="file" accept="image/*" onchange="SettingsPage.uploadMedia(this, 'acc-banner')" class="text-[11px] text-zinc-500 mt-1">
                            </div>
                        </div>
                        <input name="website_url" id="acc-web" placeholder="Portfolio URL" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input name="location" id="acc-loc" placeholder="Location" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input name="tags_csv" id="acc-tags" placeholder="Profile tags (comma separated)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input name="prefs_csv" id="acc-prefs" placeholder="Feed & search preference tags (comma separated)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <button type="submit" class="px-5 py-2 rounded-full bg-flinch-500 text-white text-xs font-semibold">Update Account</button>
                    </form>
                </section>

                <section class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-5 space-y-3">
                    <h2 class="font-bold text-base">Security & Password</h2>
                    <form id="password-form" class="space-y-3">
                        <input name="current_password" type="password" placeholder="Current password (if set)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input name="new_password" type="password" required minlength="8" placeholder="New password (min 8 chars)" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <button type="submit" class="px-5 py-2 rounded-full border border-zinc-300 dark:border-zinc-700 text-xs font-semibold">Change Password</button>
                    </form>
                    <div class="pt-3 border-t border-zinc-100 dark:border-zinc-900">
                        <div class="text-xs font-semibold mb-2">Connected OAuth Accounts</div>
                        <div id="oauth-links" class="flex flex-wrap gap-2 text-xs"></div>
                    </div>
                </section>

                <section class="border border-zinc-200 dark:border-zinc-800 rounded-2xl p-5 space-y-3">
                    <h2 class="font-bold text-base">Manage Devices & Active Sessions</h2>
                    <div id="devices-list" class="space-y-2 text-sm text-zinc-500">Loading devices...</div>
                </section>

                <section class="border border-red-500/30 rounded-2xl p-5 space-y-3">
                    <h2 class="font-bold text-base text-red-500">Danger Zone — Delete Account</h2>
                    <p class="text-xs text-zinc-500">Permanently deletes your profile, projects, updates, and encrypted message history.</p>
                    <form id="delete-form" class="space-y-3">
                        <input name="password" type="password" placeholder="Enter password (or leave blank if OAuth-only)" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <input name="confirm" placeholder="Type DELETE to confirm" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none">
                        <button type="submit" class="px-5 py-2 rounded-full bg-red-600 text-white text-xs font-semibold">Delete My Account</button>
                    </form>
                </section>
            </div>
        </main>
        <div id="shell-right"></div>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const SettingsPage = {
            async init() {
                const ok = await FlinchShell.boot('settings', true);
                if (!ok) return;
                const u = FlinchShell.state.user;
                document.getElementById('st-text').value = u.status_text || '';
                document.getElementById('st-duration').value = u.status_duration || '1d';
                document.getElementById('acc-first').value = u.first_name || '';
                document.getElementById('acc-last').value = u.last_name || '';
                document.getElementById('acc-username').value = u.username || '';
                document.getElementById('acc-bm').value = u.birth_month || '';
                document.getElementById('acc-by').value = u.birth_year || '';
                document.getElementById('acc-gender').value = u.gender || '';
                document.getElementById('acc-role').value = u.creator_role || '';
                document.getElementById('acc-bio').value = u.bio || '';
                document.getElementById('acc-avatar').value = u.avatar_url || '';
                document.getElementById('acc-banner').value = u.banner_url || '';
                document.getElementById('acc-web').value = u.website_url || '';
                document.getElementById('acc-loc').value = u.location || '';
                document.getElementById('acc-tags').value = (u.tags || []).join(', ');
                document.getElementById('acc-prefs').value = (u.preferred_tags || []).join(', ');

                this.renderOAuth(u.oauth_providers || []);
                this.loadDevices();
                this.bindForms();
            },
            async uploadMedia(input, targetId) {
                if (!input.files?.[0]) return;
                try {
                    const res = await FlinchShell.uploadFile(input.files[0]);
                    document.getElementById(targetId).value = res.url;
                    FlinchShell.toast('Uploaded');
                } catch (e) { FlinchShell.toast(e.message, true); }
            },
            renderOAuth(linked) {
                const providers = ['github', 'x', 'tiktok', 'google', 'facebook'];
                const linkedSet = new Set(linked.map((l) => l.provider));
                document.getElementById('oauth-links').innerHTML = providers.map((p) => {
                    if (linkedSet.has(p)) {
                        return `<button onclick="SettingsPage.unlink('${p}')" class="px-3 py-1.5 rounded-full bg-emerald-500/15 text-emerald-500 font-semibold">${p.toUpperCase()} Connected (Unlink)</button>`;
                    }
                    return `<a href="/api/oauth/${p}/redirect?token=${encodeURIComponent(FlinchShell.state.accessToken)}" class="px-3 py-1.5 rounded-full border border-zinc-300 dark:border-zinc-700 font-semibold">Link ${p.toUpperCase()}</a>`;
                }).join('');
            },
            async unlink(provider) {
                try {
                    await FlinchShell.api(`/oauth/${provider}/unlink`, { method: 'POST' });
                    FlinchShell.toast(`Unlinked ${provider}`);
                    location.reload();
                } catch (e) { FlinchShell.toast(e.message, true); }
            },
            async loadDevices() {
                const box = document.getElementById('devices-list');
                const data = await FlinchShell.api(`/auth/sessions?refresh_token=${encodeURIComponent(FlinchShell.state.refreshToken)}`);
                box.innerHTML = data.sessions.map((s) => `
                    <div class="p-3 rounded-xl border border-zinc-200 dark:border-zinc-800 flex items-center justify-between">
                        <div>
                            <div class="font-semibold text-zinc-900 dark:text-white">${FlinchShell.esc(s.device_name)} ${s.is_current ? '<span class="text-[10px] px-2 py-0.5 rounded-full bg-flinch-500/15 text-flinch-500 ml-1">Current</span>' : ''}</div>
                            <div class="text-xs text-zinc-500">IP: ${FlinchShell.esc(s.ip_address)} · Active: ${FlinchShell.esc(s.last_used_at)}</div>
                        </div>
                        <button onclick="SettingsPage.revoke('${s.id}')" class="text-xs text-red-500 hover:underline">Revoke</button>
                    </div>`).join('') || '<div class="text-xs">No active sessions.</div>';
            },
            async revoke(id) {
                await FlinchShell.api(`/auth/sessions/${id}`, { method: 'DELETE' });
                FlinchShell.toast('Device session revoked');
                this.loadDevices();
            },
            bindForms() {
                const uInput = document.getElementById('acc-username');
                const uStat = document.getElementById('acc-username-status');
                let t;
                uInput.addEventListener('input', () => {
                    clearTimeout(t);
                    t = setTimeout(async () => {
                        const res = await FlinchShell.api(`/auth/check-username?username=${encodeURIComponent(uInput.value.trim())}`);
                        uStat.textContent = res.available ? 'Username available' : (res.reason || 'Unavailable');
                        uStat.className = `text-xs mt-1 ${res.available ? 'text-emerald-500' : 'text-red-500'}`;
                    }, 250);
                });

                document.getElementById('status-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    await FlinchShell.api('/creators/me/status', { method: 'PATCH', body: JSON.stringify(payload) });
                    FlinchShell.toast('Status updated');
                });

                document.getElementById('account-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    payload.tags = (payload.tags_csv || '').split(',').map((s) => s.trim()).filter(Boolean);
                    payload.preferred_tags = (payload.prefs_csv || '').split(',').map((s) => s.trim()).filter(Boolean);
                    delete payload.tags_csv;
                    delete payload.prefs_csv;
                    try {
                        await FlinchShell.api('/creators/me', { method: 'PATCH', body: JSON.stringify(payload) });
                        FlinchShell.toast('Account updated');
                    } catch (err) { FlinchShell.toast(err.message, true); }
                });

                document.getElementById('password-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    try {
                        await FlinchShell.api('/auth/password', { method: 'POST', body: JSON.stringify(payload) });
                        FlinchShell.toast('Password updated. Please sign in again.');
                        FlinchShell.clearSession();
                        window.location.href = '/login';
                    } catch (err) { FlinchShell.toast(err.message, true); }
                });

                document.getElementById('delete-form').addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const payload = Object.fromEntries(new FormData(e.target).entries());
                    try {
                        await FlinchShell.api('/auth/account', { method: 'DELETE', body: JSON.stringify(payload) });
                        FlinchShell.clearSession();
                        window.location.href = '/register';
                    } catch (err) { FlinchShell.toast(err.message, true); }
                });
            }
        };
        document.addEventListener('DOMContentLoaded', () => SettingsPage.init());
    </script>
</body>
</html>
```

---

### 9. End-to-End Encrypted Private Chat (`htdocs/messages.html`)

#### `htdocs/messages.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Encrypted Messages — Flinch</title>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>tailwind.config = { darkMode: 'class', theme: { extend: { fontFamily: { sans: ['"DM Sans"', 'sans-serif'] }, colors: { flinch: { 500: '#1d9bf0', 600: '#1a8cd8' } } } } };</script>
</head>
<body class="bg-white text-zinc-900 dark:bg-black dark:text-zinc-100 font-sans antialiased">
    <div class="min-h-screen max-w-7xl mx-auto flex justify-center">
        <div id="shell-nav"></div>
        <main class="flex-1 flex border-r border-zinc-200 dark:border-zinc-800 h-screen overflow-hidden">
            <div class="w-72 border-r border-zinc-200 dark:border-zinc-800 flex flex-col">
                <div class="p-4 border-b border-zinc-200 dark:border-zinc-800 space-y-2">
                    <div class="flex items-center justify-between">
                        <h1 class="font-bold text-base flex items-center gap-1.5"><i class="ph-fill ph-lock-simple text-emerald-500"></i> E2E Chat</h1>
                    </div>
                    <input id="chat-new-user" placeholder="Start chat by @username..." onkeydown="if(event.key==='Enter') ChatPage.openThread(this.value.replace(/^@/,'').trim())" class="w-full px-3 py-1.5 rounded-full bg-zinc-100 dark:bg-zinc-900 text-xs outline-none">
                </div>
                <div id="conv-list" class="flex-1 overflow-y-auto divide-y divide-zinc-100 dark:divide-zinc-900"></div>
            </div>

            <div class="flex-1 flex flex-col">
                <div id="chat-header" class="p-4 border-b border-zinc-200 dark:border-zinc-800 text-sm font-semibold text-zinc-500">Select a creator to start an end-to-end encrypted conversation</div>
                <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
                <div id="chat-composer" class="hidden p-3 border-t border-zinc-200 dark:border-zinc-800 space-y-2">
                    <div id="chat-media-preview" class="flex gap-2 flex-wrap"></div>
                    <div class="flex items-center gap-1">
                        <button type="button" onclick="ChatPage.fmt('**','**')" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-b"></i></button>
                        <button type="button" onclick="ChatPage.fmt('*','*')" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-text-italic"></i></button>
                        <button type="button" onclick="ChatPage.fmt('\`','\`')" class="p-1.5 rounded hover:bg-zinc-100 dark:hover:bg-zinc-900 text-zinc-500"><i class="ph ph-code"></i></button>
                        <label class="cursor-pointer p-1.5 rounded hover:bg-flinch-500/10 text-flinch-500"><i class="ph ph-image"></i><input type="file" accept="image/*" class="hidden" onchange="ChatPage.upload(this)"></label>
                        <label class="cursor-pointer p-1.5 rounded hover:bg-flinch-500/10 text-flinch-500"><i class="ph ph-video-camera"></i><input type="file" accept="video/mp4,video/webm,video/quicktime" class="hidden" onchange="ChatPage.upload(this)"></label>
                    </div>
                    <div class="flex gap-2 items-end">
                        <textarea id="chat-input" rows="2" placeholder="Encrypted message (drag/paste images or video)..." class="flex-1 px-3.5 py-2 rounded-2xl bg-zinc-100 dark:bg-zinc-900 text-sm outline-none resize-none"></textarea>
                        <button onclick="ChatPage.send()" class="px-5 py-2.5 rounded-full bg-flinch-500 text-white text-sm font-semibold">Send</button>
                    </div>
                </div>
            </div>
        </main>
    </div>
    <script src="/assets/js/shell.js"></script>
    <script>
        const ChatPage = {
            peer: null,
            pendingMedia: [],
            pollTimer: null,
            async init() {
                const ok = await FlinchShell.boot('messages', true);
                if (!ok) return;
                await this.loadConversations();
                const to = new URLSearchParams(window.location.search).get('to');
                if (to) await this.openThread(to);
                const ta = document.getElementById('chat-input');
                FlinchShell.bindDropAndPaste(ta, (res) => {
                    this.pendingMedia.push(res.url);
                    this.renderPendingMedia();
                });
            },
            b64Encode(buf) {
                return btoa(String.fromCharCode(...new Uint8Array(buf)));
            },
            b64Decode(str) {
                return Uint8Array.from(atob(str), (c) => c.charCodeAt(0));
            },
            async deriveAesKey(peerPubJwkStr) {
                const myPrivStr = localStorage.getItem(`flinch_e2e_priv_${FlinchShell.state.user.id}`);
                const myPriv = await crypto.subtle.importKey('jwk', JSON.parse(myPrivStr), { name: 'ECDH', namedCurve: 'P-256' }, false, ['deriveKey']);
                const peerPub = await crypto.subtle.importKey('jwk', JSON.parse(peerPubJwkStr), { name: 'ECDH', namedCurve: 'P-256' }, false, []);
                return crypto.subtle.deriveKey({ name: 'ECDH', public: peerPub }, myPriv, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
            },
            async encryptPayload(obj, peerPubStr) {
                const aes = await this.deriveAesKey(peerPubStr);
                const iv = crypto.getRandomValues(new Uint8Array(12));
                const encoded = new TextEncoder().encode(JSON.stringify(obj));
                const cipher = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, aes, encoded);
                return { ciphertext: this.b64Encode(cipher), iv: this.b64Encode(iv) };
            },
            async decryptMessage(m) {
                try {
                    const isMine = m.sender_id === FlinchShell.state.user.id;
                    const peerPubStr = isMine ? m.recipient_public_key : m.sender_public_key;
                    const aes = await this.deriveAesKey(peerPubStr);
                    const plain = await crypto.subtle.decrypt({ name: 'AES-GCM', iv: this.b64Decode(m.iv) }, aes, this.b64Decode(m.ciphertext));
                    return JSON.parse(new TextDecoder().decode(plain));
                } catch (e) {
                    return { text: '[Encrypted with another device key]', media: [] };
                }
            },
            async loadConversations() {
                const data = await FlinchShell.api('/messages/conversations');
                const box = document.getElementById('conv-list');
                box.innerHTML = data.conversations.map((c) => `
                    <button onclick="ChatPage.openThread('${FlinchShell.esc(c.peer.username)}')" class="w-full p-3.5 text-left hover:bg-zinc-100 dark:hover:bg-zinc-900 flex items-center gap-3">
                        ${FlinchShell.avatarHtml(c.peer.avatar_url, c.peer.display_name, 'w-10 h-10')}
                        <div class="min-w-0 flex-1">
                            <div class="font-bold text-sm truncate">${FlinchShell.esc(c.peer.display_name)}</div>
                            <div class="text-xs text-zinc-500 truncate">@${FlinchShell.esc(c.peer.username)}</div>
                        </div>
                        ${c.unread_count > 0 ? `<span class="px-2 py-0.5 rounded-full bg-flinch-500 text-white text-[10px] font-bold">${c.unread_count}</span>` : ''}
                    </button>`).join('') || '<div class="p-6 text-xs text-zinc-500 text-center">No conversations yet.</div>';
            },
            async openThread(username) {
                if (!username) return;
                try {
                    const data = await FlinchShell.api(`/messages/thread/${encodeURIComponent(username)}`);
                    this.peer = data.peer;
                    document.getElementById('chat-header').innerHTML = `
                        <div class="flex items-center justify-between">
                            <a href="/@${FlinchShell.esc(this.peer.username)}" class="flex items-center gap-2.5 text-zinc-900 dark:text-white">
                                ${FlinchShell.avatarHtml(this.peer.avatar_url, this.peer.display_name, 'w-8 h-8')}
                                <span>${FlinchShell.esc(this.peer.display_name)}</span>
                            </a>
                            <span class="text-xs text-emerald-500 flex items-center gap-1"><i class="ph-fill ph-shield-check"></i> End-to-End Encrypted</span>
                        </div>`;
                    document.getElementById('chat-composer').classList.remove('hidden');
                    await this.renderMessages(data.messages);
                    clearInterval(this.pollTimer);
                    this.pollTimer = setInterval(() => this.refreshThread(), 4000);
                } catch (e) {
                    FlinchShell.toast(e.message, true);
                }
            },
            async refreshThread() {
                if (!this.peer) return;
                const data = await FlinchShell.api(`/messages/thread/${encodeURIComponent(this.peer.username)}`);
                await this.renderMessages(data.messages);
            },
            async renderMessages(messages) {
                const box = document.getElementById('chat-messages');
                const items = [];
                for (const m of messages) {
                    const dec = await this.decryptMessage(m);
                    const isMine = m.sender_id === FlinchShell.state.user.id;
                    items.push(`
                        <div class="flex ${isMine ? 'justify-end' : 'justify-start'}">
                            <div class="max-w-md px-4 py-2.5 rounded-2xl text-sm ${isMine ? 'bg
