# Использование глобальных переменных

Обычное использование глобальных переменных может быть небезопасно. Для того что бы убезопасить эти переменные от разных инъекций и т.д. вам необходимо использовать объект `request` и необходимо вам переменную из списка ниже.

# Список функций

### get[]

Пример:

> `$login = @$this->request->get['login']`

***

### post[]

Пример:

> `$login = @$this->request->post['login']`

***

### request[]

Пример:

> `$login = @$this->request->request['login']`

***

### cookie[]

Пример:

> `$login = @$this->request->coockie['login']`

***

### files[]

Пример:

> `$login = @$this->request->files['login']`

***

### server[]

Пример:

> `$login = @$this->request->server['REMOTE_ADDR']`



