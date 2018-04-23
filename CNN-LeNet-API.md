Мини-API для простого использования сети. Непосредственно модуль API - NeuralNetworkAPI.py, пример его использования - ExampleAPINeuralNetwork.py.

Для его использования необходимо импортировать из модуля NeuralNetworkAPI функцию classificate. Данная функция умеет работать в двух режимах:
1. Классификация:
* recognize_image - изображение в виде бинарной строки.    
* type = "lenet_classification_max" - для полностью обученной СНС LeNet.        
* Возвращаемое значение - распознанная цифра, int от 0 до 9, если значение type неправильное, то -1.    
2. Обучение:
* recognize_image = None.    
* type = "lenet_teach" - для СНС LeNet с параметрами по умолчанию.    
* Возвращаемое значение отсутствует.

Для запуска этих файлов необходимы python не ниже 3.5, tensorflow 1.5 и выше, пакеты для python: pillow (PIL image), numpy и h5py.