# 🎬 Lottie Player · High-performance WebAssembly Animation Player

[![npm version](https://img.shields.io/npm/v/@minsize/rlottie.svg)](https://www.npmjs.com/package/@minsize/rlottie)
[![bundle size](https://img.shields.io/bundlephobia/minzip/@minsize/rlottie)](https://bundlephobia.com/package/@minsize/rlottie)
[![license](https://img.shields.io/npm/l/@minsize/rlottie)](https://github.com/minsize/rlottie/blob/main/LICENSE)

> Профессиональный плеер для Lottie-анимаций с **Web Worker** и **WASM** движком [RLottie](https://github.com/Samsung/rlottie) от Samsung.  
🚀 Минимальная нагрузка на основной поток — максимальная производительность.

## ✨ Особенности

- ⚡ **Высокая производительность** — рендеринг в отдельном Worker'е через WASM
- 🎯 **Низкая нагрузка на UI** — основной поток не блокируется отрисовкой
- 🔄 **Группировка анимаций** — один экземпляр анимации для множества плееров
- 📦 **Простой API** — создание, управление, события
- 🖼️ **Адаптивный размер** — динамическое изменение разрешения
- 🧹 **Автоочистка ресурсов** — корректное завершение работы

## 📦 Установка

```bash
npm install @minsize/rlottie
```

## 🚀 Быстрый старт

```javascript
import { createPlayer } from '@minsize/rlottie';

// Создаем canvas элемент
const canvas = document.createElement('canvas');
document.body.appendChild(canvas);

// Запускаем анимацию
const player = createPlayer({
  canvas,
  movie: 'https://example.com/animation.json', // или JSON объект/строка
  loop: true,
  width: 300,
  height: 300
});

// Остановка через 5 секунд
setTimeout(() => player.dispose(), 5000);
```

## 🎮 API плеера

### Свойства

| Свойство      | Тип       | Описание                    |
| ------------- | --------- | --------------------------- |
| `paused`      | `boolean` | На паузе ли воспроизведение |
| `loop`        | `boolean` | Зациклена ли анимация       |
| `frame`       | `number`  | Текущий кадр                |
| `totalFrames` | `number`  | Всего кадров                |

### Методы

```javascript
player.play()                 // ▶️ Запустить
player.pause()                // ⏸️ Остановить
player.toggle()               // 🔄 Переключить
player.resize(width, height)  // 📐 Изменить размер
player.dispose()              // 🗑️ Удалить плеер
```

### События

```javascript
player.on('mount', (totalFrames) => {
  console.log(`Анимация загружена, кадров: ${totalFrames}`);
});

player.on('play', () => console.log('▶️ Воспроизведение'));
player.on('pause', () => console.log('⏸️ Пауза'));
player.on('end', () => console.log('🏁 Анимация завершена'));
player.on('rendered', () => console.log('🎨 Первый кадр отрисован'));
player.on('dispose', () => console.log('🧹 Плеер удален'));
```

## ⚙️ Глобальное API модуля

```javascript
import { 
  createPlayer, 
  disposePlayer, 
  updateConfig,
  play,
  pause 
} from '@minsize/rlottie';

// Управление всеми плеерами
play()   // Запустить все анимации
pause()  // Остановить все анимации

// Удаление плеера (по объекту, canvas или ID)
disposePlayer(player)
disposePlayer(canvasElement)
disposePlayer('animation-id')

// Обновление конфигурации
updateConfig({ workerUrl: '/path/to/worker.js' })
```

## 🧩 Группировка анимаций (оптимизация)

Когда одна анимация используется в нескольких местах — используйте `id`:

```javascript
const animationId = 'shared-sticker';

// Первый плеер (маленький)
const player1 = createPlayer({
  id: animationId,
  movie: stickerJSON,
  canvas: document.querySelector('#canvas1'),
  width: 100,
  height: 100
});

// Второй плеер (большой)
const player2 = createPlayer({
  id: animationId,
  movie: stickerJSON,
  canvas: document.querySelector('#canvas2'),
  width: 200,
  height: 200
});

// ✅ Будет создан ОДИН процесс рендеринга (на максимальный размер 200×200)
// ✅ Оба плеера получают готовые кадры без дублирования вычислений
```

## 🔧 Настройка Worker (важно для бандлеров)

### Vite
```javascript
import workerUrl from '@minsize/rlottie/dist/worker?url';
import { updateConfig, createPlayer } from '@minsize/rlottie';

updateConfig({ workerUrl });

// Теперь можно создавать плееры
const player = createPlayer({ /* ... */ });
```

### Webpack
```javascript
// webpack.config.js
{
  test: /worker\.js$/,
  use: { loader: 'worker-loader' }
}

// В коде
import Worker from '@minsize/rlottie/dist/worker';
import { updateConfig } from '@minsize/rlottie';

updateConfig({ workerUrl: URL.createObjectURL(new Blob([Worker])) });
```

### Next.js
```javascript
// next.config.js
{
  webpack(config) {
    config.output.webassemblyModuleFilename = 'static/wasm/[modulehash].wasm';
    return config;
  }
}
```

## 🌐 Загрузка с другого домена (CORS)

```javascript
import { updateConfig } from '@minsize/rlottie';

updateConfig({
  workerUrl: async () => {
    const response = await fetch('https://cdn.example.com/worker.js', {
      mode: 'cors'
    });
    const blob = await response.blob();
    return URL.createObjectURL(blob);
  }
});
```

## 📊 Примеры использования

### Базовый плеер с контролем
```javascript
const player = createPlayer({
  canvas: document.getElementById('canvas'),
  movie: animationJSON,
  width: 400,
  height: 400
});

// Кастомные кнопки управления
document.getElementById('playBtn').onclick = () => player.play();
document.getElementById('pauseBtn').onclick = () => player.pause();
document.getElementById('stopBtn').onclick = () => player.dispose();
```

### Динамическое изменение размера
```javascript
window.addEventListener('resize', () => {
  const { width, height } = container.getBoundingClientRect();
  player.resize(width, height);
});
```

## 🧠 Как это работает

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Main Thread   │     │   Web Worker     │     │  WASM (RLottie) │
│                 │     │                  │     │                 │
│  createPlayer() │────▶│   Загрузка JSON  │────▶│  Парсинг        │
│  Canvas         │◀────│   Отрисовка      │◀────│ Рендеринг кадра │
│  UI Events      │     │   Управление     │     │ Буферизация     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

## 📝 Требования

- Браузер с поддержкой WebAssembly и Web Workers
- ES6+ окружение

## 📄 Лицензия

MIT © [minsize](https://github.com/minsize)

---

⭐ **Звезда на GitHub** — если проект полезен!  
🐛 **Issue** — если нашли баг  
💡 **PR** — если хотите улучшить