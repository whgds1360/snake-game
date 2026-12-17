# Snake Game

## Репозиторий - эксперимент

## Запуск


```bash
git clone https://github.com/whgds1360/snake-game.git
cd snake-game
python -m pip install -r requirements.txt
cd game
python main.py
```

Управление стрелками. Игра заканчивается при столкновении со стеной или хвостом. Для победы нужно заполнить всё поле.

## Структура

```text
game/
├── entities/     # змейка и еда
├── scenes/       # меню, игра и остальные экраны
├── utils/        # движение и загрузка настроек
├── assets/       # изображения и иконки
├── config.ini    # настройки игры
└── main.py       # запуск приложения
```

[Скриншоты игры](screenshots/)
