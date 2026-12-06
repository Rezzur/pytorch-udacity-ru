# Введение в PyTorch • Udacity на русском

Адаптированный перевод [раздела intro-to-pytorch](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/README.md): все восемь частей, в том же порядке и с заданиями в тех же местах. Формулы, условия и объяснения приведены по-русски; названия функций и часть технических комментариев оставлены в оригинале. Решения не встроены в учебные ноутбуки.

## Как начать в Windows

1. Склонируй репозиторий командой git clone https://github.com/Rezzur/pytorch-udacity-ru.git и открой терминал в папке pytorch-udacity-ru. Не выноси ноутбуки из неё: они используют assets, helper.py и fc_model.py рядом.
2. Если PyTorch ещё не установлен, выбери Windows и свой вариант CPU/CUDA в [инструкции PyTorch](https://pytorch.org/get-started/locally/) и установи torch и torchvision в то же окружение, из которого запустишь Jupyter.
3. При необходимости установи JupyterLab и библиотеки: python -m pip install jupyterlab matplotlib numpy. Открой Jupyter командой python -m jupyterlab.
4. Начни с 01.ipynb. Выполняй ячейки сверху вниз, отдельно дописывая TODO: заготовки с многоточием и пустые блоки нужно заполнить, прежде чем запускать связанные ячейки.
5. MNIST и Fashion-MNIST подгружаются через torchvision. Для частей 7–8 скачай отдельно [Cat_Dog_data.zip от Udacity](https://s3.amazonaws.com/content.udacity-data.com/nd089/Cat_Dog_data.zip) и распакуй Cat_Dog_data рядом с ноутбуками. Внутри ожидаются train и test, а в них папки отдельных классов.

Сделаны небольшие правки старого кода: next(iterator) вместо iterator.next(), один путь к данным в частях 7–8, проверка доступности CUDA перед сравнением устройств. В шестой части демонстрация несовпадения размеров не подменяет исходную обученную модель. Проверены структура файлов и синтаксис ячеек; полное обучение и скачивание датасетов не запускались.

## Ноутбуки

- [Часть 1. Тензоры в PyTorch](01.ipynb). Три упражнения на прямой проход, затем обмен данными с NumPy. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%201%20-%20Tensors%20in%20PyTorch%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%201%20-%20Tensors%20in%20PyTorch%20%28Solution%29.ipynb).
- [Часть 2. Полносвязные нейросети](02.ipynb). Ручные матрицы, softmax, nn.Module и nn.Sequential. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%202%20-%20Neural%20Networks%20in%20PyTorch%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%202%20-%20Neural%20Networks%20in%20PyTorch%20%28Solution%29.ipynb).
- [Часть 3. Обучение сети на MNIST](03.ipynb). Логиты и функции потерь, autograd, SGD и цикл обучения. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%203%20-%20Training%20Neural%20Networks%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%203%20-%20Training%20Neural%20Networks%20%28Solution%29.ipynb).
- [Часть 4. Практика: Fashion-MNIST](04.ipynb). Самостоятельно собрать и обучить классификатор одежды. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%204%20-%20Fashion-MNIST%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%204%20-%20Fashion-MNIST%20%28Solution%29.ipynb).
- [Часть 5. Валидация, инференс и dropout](05.ipynb). Проверить качество на отложенных данных, сравнить модели с dropout и без. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%205%20-%20Inference%20and%20Validation%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%205%20-%20Inference%20and%20Validation%20%28Solution%29.ipynb).
- [Часть 6. Сохранение и загрузка моделей](06.ipynb). Сохранить веса, восстановить архитектуру и загрузить чекпойнт. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%206%20-%20Saving%20and%20Loading%20Models.ipynb).
- [Часть 7. Загрузка изображений и аугментации](07.ipynb). Загрузить фотографии через ImageFolder и настроить преобразования. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%207%20-%20Loading%20Image%20Data%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%207%20-%20Loading%20Image%20Data%20%28Solution%29.ipynb).
- [Часть 8. Transfer learning](08.ipynb). Заморозить предобученный backbone и обучить классификатор кошек и собак. [Оригинал](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%208%20-%20Transfer%20Learning%20%28Exercises%29.ipynb). [Решение Udacity](https://github.com/udacity/deep-learning-v2-pytorch/blob/master/intro-to-pytorch/Part%208%20-%20Transfer%20Learning%20%28Solution%29.ipynb).

## Чтение без запуска кода

[Русский конспект всех восьми частей](guide.md).

Код и иллюстрации Udacity распространяются по [лицензии MIT](LICENSE).
