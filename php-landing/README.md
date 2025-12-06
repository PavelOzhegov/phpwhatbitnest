# Bitnest Landing Page - PHP Version

Готовая к развёртыванию версия лендинга на чистом PHP/HTML/CSS.

## 📦 Содержимое

- `index.php` - главный файл лендинга
- `style.css` - стили оформления
- `images/` - папка с изображениями (3 файла)
  - `hedgehog.jpg` - Ёжик в тумане (с текстом "ЗАЕБАЛО", без водяного знака)
  - `wonka.jpg` - Willy Wonka
  - `lukashin.jpg` - кадр из "Иронии судьбы"

## 🚀 Как развернуть на хостинге

### Вариант 1: Простой хостинг (cPanel, DirectAdmin и т.п.)

1. Скачайте все файлы из папки `php-landing/`
2. Загрузите их через FTP или файловый менеджер хостинга в корневую директорию сайта (обычно `public_html/` или `www/`)
3. Убедитесь, что структура выглядит так:
   ```
   public_html/
   ├── index.php
   ├── style.css
   └── images/
       ├── hedgehog.jpg
       ├── wonka.jpg
       └── lukashin.jpg
   ```
4. Откройте ваш домен в браузере - лендинг готов!

### Вариант 2: Nginx/Apache сервер

#### Для Nginx:
```nginx
server {
    listen 80;
    server_name ваш-домен.com;
    root /var/www/bitnest;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
    }
}
```

#### Для Apache:
```apache
<VirtualHost *:80>
    ServerName ваш-домен.com
    DocumentRoot /var/www/bitnest
    
    <Directory /var/www/bitnest>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

### Вариант 3: Только HTML (без PHP)

Если ваш хостинг не поддерживает PHP, просто переименуйте `index.php` в `index.html` - весь код совместим с обычным HTML!

```bash
mv index.php index.html
```

## ⚙️ Настройка Facebook Pixel

Чтобы добавить Facebook Pixel:

1. Откройте файл `index.php`
2. Найдите секцию с комментарием "МЕСТО ДЛЯ FACEBOOK/META PIXEL" (строки 22-45)
3. Раскомментируйте код (уберите `<!--` и `-->`)
4. Замените `YOUR_PIXEL_ID` на ваш реальный ID пикселя

## 🎨 Дизайн

- **Стиль**: Минималистичный, как на oldschoolnewbody.com
- **Цвета**: Чёрный текст на белом фоне, красные акценты для CTA
- **Шрифт**: Georgia (serif) для читабельности длинного текста
- **Адаптивность**: Полностью отзывчивый дизайн для всех устройств

## 🔗 Call-to-Action

Все кнопки ведут на: `https://t.me/whatbitnestis`

## 📱 Мобильная версия

Лендинг полностью адаптирован под мобильные устройства:
- Телефоны (до 480px)
- Планшеты (до 768px)
- Десктопы (свыше 768px)

## 💡 Советы по оптимизации

1. **Сжатие изображений**: Изображения уже оптимизированы
2. **CDN**: Рассмотрите использование CDN для быстрой загрузки
3. **SSL/HTTPS**: Настройте бесплатный Let's Encrypt сертификат
4. **Caching**: Включите кэширование статических файлов на сервере

## 📊 SEO

В коде уже настроены:
- Meta description
- Open Graph теги (для социальных сетей)
- Twitter Card теги
- Правильная структура заголовков (H1, H2, H3)

## 🆘 Поддержка

Если у вас возникли вопросы по развёртыванию, свяжитесь через Telegram канал.

---

**Версия**: 1.0  
**Дата**: Декабрь 2024  
**Автор**: Павел
