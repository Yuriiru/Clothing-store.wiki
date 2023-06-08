## 1 Установка среды разработки
Перед началом использования интернет-магазина необходимо скачать и установить среду разработки IntelliJ IDEA версии Ultimate. Инструкция находится на сайте https://skillbox.ru/media/base/kak_ustanovit_jdk_i_sredu_razrabotki_intellij_
idea/, где вторая часть сайта, подробно рассказывает поэтапную установку и настройку программы. 

![INTe](https://sun9-39.userapi.com/impg/faNMbZlNTJW-_pIHsSPm6a2f6zh9BejUS5ecdw/m8RTNns1qvM.jpg?size=214x214&quality=95&sign=b2a87765a07865dda6f09cfd2882d4a5&type=album)

## 2 Установка приложения
После успешной установки среды разработки нужно перейти по ссылке https://github.com/Yuriiru/Clothing-store (GitHub - веб-сервис для хостинга IT-проектов) и нажать на зеленую кнопку «Code». Необходимо выбрать пункт «Download ZIP», представленный на рисунке 1.

![Загрузка проекта](https://sun9-40.userapi.com/impg/hcgt1sf_ZlK30iqrPDoaaP_ok8nTjdgBfitWdA/VdCVkZXzOls.jpg?size=428x396&quality=96&sign=0f12f07463bf6b2082c00fbed33d0a6c&type=album)
Рисунок 1 – Загрузка проекта <br>

Далее необходимо выбрать место для сохранения проекта, если ваша операционная система Windows, а если macOS, то скаченный файл будет находиться в вкладке «Downloads», как показано на рисунке 2. 

![Сохранение проекта](https://sun9-48.userapi.com/impg/q1OW6OMeAv_QQeLtCzKX2Z6TdLRlF2XgIikLgw/n-9nj_VZrJk.jpg?size=142x188&quality=96&sign=75296537a12979affc4ae2750c9525bc&type=album)
Рисунок 2 – Сохранение проекта <br>
После завершения скачивания, распакуйте архив, так же в любое удобное место. Необходимо нажать на файл правой кнопкой мыши и нажать «Извлечь все» или открыть в любом приложении, которое архивирует файлы, рисунок 3.

![Распаковка проекта](https://sun59-2.userapi.com/impg/EU1GAfXrrD46D0CAvQKzGJ2pD3P6IaRD_w7u_Q/-gKbj5fiUnw.jpg?size=688x396&quality=96&sign=61aba1e8497b26d0f8930a1f630c085f&type=album)

Рисунок 3 – Распаковка архива <br>
Выберите папку для извлечения и нажмите «Извлечь» / «Экспортировать», рисунок 4. 

![Выбор папки](https://sun9-68.userapi.com/impg/IQigiTAON4I8wtw2tCJ2JKZnlmBPNyJLkqWzAg/vowPy45n4yk.jpg?size=676x446&quality=96&sign=0d4fadc380be6a367fea1ca8bd7d2d90&type=album)
Рисунок 4 – Выбор папки <br>
Следующий этап заключается в открытии данной папки с проектом в среде разработки. <br>
Скачайте все драйвера и всё, что вам предложит справа внизу среда разработки. Нельзя закрывать проект, пока он все не скачает, ран не запускать.

![Предложения](https://sun9-23.userapi.com/impg/70oEtAvXx8FsRd3n5Muwr9HgNgVR7eDFBqHe1A/vmFyJZYEZiI.jpg?size=326x142&quality=96&sign=18220dcc034f5bde4d596efc41dc9cb1&type=album)
Рисунок 5 – Предложения<br>
Далее следует открыть PostgreSQL (или любую другую базу данных) и создать в нем пустую базу «Shop».<br>
Откройте файл ‘application.properties’ в IntelliJ IDEA и произвести настройки а именно: проверить порт (обычно 5432).<br>
Юзера оставляем, пароль – тот который вы вводите второй раз при входе в базу данных, три строчки оставляем. Где uploadpath задаем полностью англоязычный путь, где у нас будут хранится фотографии товаров после добавления.<br>

![«application.properties» ](https://sun9-15.userapi.com/impg/TxdIqb6BXf-UXuHXV3jFCVrL3pInu33XLvLKdQ/G8CK-U3aQco.jpg?size=950x412&quality=96&sign=52d8a30e20d12045a019a0af87d2a3c1&type=album)
Рисунок 6 – файл «application.properties»<br>
Откройте в IntelliJ IDEA базу данных (справа вверху) нажать на плюс и выбрать PostgreSQL (слона) и задать все настройки базы данных. Изменить название на верное “Shop”, задать пароль и нажать на тест коннекшн.

![добавление БД](https://sun9-39.userapi.com/impg/vI0FwQFMFxU8GC5zGDwnhC2hjitzE9hyGpsn1Q/8hRtnOV1nMA.jpg?size=950x506&quality=96&sign=dd8ae6931b1e8e4c5eb5dac923964a03&type=album)
Рисунок 7 – добавление БД<br>
Если у вас операционная среда Windows, то в файле «Config.java» в пути пропишите дополнительный третий слеш, если macOS, то оставьте как показано на картинке ниже.
 
![файл «Config.java»](https://sun9-46.userapi.com/impg/LrmosLJaVX1McNDrrND-r_2lS_1ubSeiyg67bw/gkVGLiIYAik.jpg?size=694x526&quality=96&sign=18a608dab712cdd1da4d51eecdc19364&type=album)
Рисунок 8 – файл «Config.java» <br>
Нажмите на refresh в базе данных PostgreSQL, а затем run в IntelliJ IDEA.