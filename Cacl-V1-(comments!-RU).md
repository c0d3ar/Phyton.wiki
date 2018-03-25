Welcome guys! Its calc V1 with coments!
i = (input('Хотите поработать?')) # Это мы спрашивает пользователя хочет ли он использовать калькулятор
while (i != 'N'): # создает while (пока) i не будет = 'N'
    if i == 'Y': # Если i будет = Y 
        a = int(input('Введите 1 число')) # То выполнится этот код
        b = int(input('Введите 2 число'))

        def arithmetic(a, b):
            print ('Выберите ваше действие')
            deistvije = int(input('[1]- Сложение [2]- Вычетание [3]- Деление'))
            if deistvije == 1:
                res = a + b
                print (res)
            elif deistvije == 2:
                res = a - b
                print (res)
            elif deistvije == 3:
                res = a / b
                print (res)
                res = a % b
                print ('Остаток при делении ' + res)
            else:
                print ('Неизвестная операция')
        arithmetic(a, b)
        i = (input('Хотите продолжить работу?'))

