1
n = [int(x) for x in input().split()] # преобразуем числа в списке

2
def is_valid_password(password): # функция
    s = password.split(':')
    if len(s) == 3 \ # проверка длины списка
    and int(s[2]) % 2 == 0 \ # проверка четности
    and len([i for i in range(1, int(s[1])+1) if int(s[1]) % i == 0]) == 2 \ # проверка на простое число
    and s[0] == s[0][::-1]: # проверка на палиодром
        return True
    else:
        return False

3
return bool(count == 0) # смена типа на буллет