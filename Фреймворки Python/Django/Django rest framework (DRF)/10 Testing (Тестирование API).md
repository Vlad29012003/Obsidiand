
## Зачем тестировать API отдельно?

Django предоставляет `TestClient` для тестирования HTML-views. DRF добавляет `APIClient` — он умеет:

- отправлять JSON нативно
- устанавливать аутентификацию одной строкой
- работать с Token и JWT без ручной установки заголовков


## Основные инструменты

| Класс                  | Описание                                                        |
| ---------------------- | --------------------------------------------------------------- |
| `APIClient`            | HTTP-клиент для тестов                                          |
| `APITestCase`          | `TestCase` + встроенный `self.client` как `APIClient`           |
| `APIRequestFactory`    | Создаёт объекты `request` без HTTP (для тестов view в изоляции) |
| `force_authenticate()` | Авторизация без проверки пароля                                 |

## Структура тестов

```
myapp/
├── tests/
│   ├── __init__.py
│   ├── test_articles.py     # тесты для Articles API
│   ├── test_auth.py         # тесты аутентификации
│   └── factories.py         # фабрики данных (factory_boy)
```

## APITestCase — базовый шаблон

```python
from rest_framework.test import APITestCase, APIClient
from rest_framework import status
from django.contrib.auth.models import User
from django.urls import reverse
from .models import Article, Category

class ArticleAPITestCase(APITestCase):

    def setUp(self):
        """Вызывается перед каждым тестом."""
        self.client = APIClient()

        # Создаём пользователей
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass123'
        )
        self.admin = User.objects.create_superuser(
            username='admin',
            password='adminpass123'
        )

        # Создаём тестовые данные
        self.category = Category.objects.create(name='Python')
        self.article = Article.objects.create(
            title='Test Article',
            content='Test content',
            author=self.user,
            category=self.category,
            is_published=True
        )

        # URL-и (лучше через reverse чем хардкод)
        self.list_url   = reverse('article-list')
        self.detail_url = reverse('article-detail', kwargs={'pk': self.article.pk})
```

## Аутентификация в тестах

```python
class AuthenticationTestCase(APITestCase):

    def setUp(self):
        self.user = User.objects.create_user('user', password='pass')

    # 1. force_authenticate — самый простой способ
    def test_force_authenticate(self):
        self.client.force_authenticate(user=self.user)
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 2. Token аутентификация
    def test_token_auth(self):
        from rest_framework.authtoken.models import Token
        token = Token.objects.create(user=self.user)
        self.client.credentials(HTTP_AUTHORIZATION=f'Token {token.key}')
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 3. JWT аутентификация
    def test_jwt_auth(self):
        # Получаем токен через эндпоинт
        response = self.client.post('/api/token/', {
            'username': 'user',
            'password': 'pass'
        }, format='json')
        access = response.data['access']
        self.client.credentials(HTTP_AUTHORIZATION=f'Bearer {access}')
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 4. Сбросить аутентификацию
    def test_logout(self):
        self.client.force_authenticate(user=self.user)
        self.client.force_authenticate(user=None)  # сброс
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

## Аутентификация в тестах

```python
class AuthenticationTestCase(APITestCase):

    def setUp(self):
        self.user = User.objects.create_user('user', password='pass')

    # 1. force_authenticate — самый простой способ
    def test_force_authenticate(self):
        self.client.force_authenticate(user=self.user)
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 2. Token аутентификация
    def test_token_auth(self):
        from rest_framework.authtoken.models import Token
        token = Token.objects.create(user=self.user)
        self.client.credentials(HTTP_AUTHORIZATION=f'Token {token.key}')
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 3. JWT аутентификация
    def test_jwt_auth(self):
        # Получаем токен через эндпоинт
        response = self.client.post('/api/token/', {
            'username': 'user',
            'password': 'pass'
        }, format='json')
        access = response.data['access']
        self.client.credentials(HTTP_AUTHORIZATION=f'Bearer {access}')
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)

    # 4. Сбросить аутентификацию
    def test_logout(self):
        self.client.force_authenticate(user=self.user)
        self.client.force_authenticate(user=None)  # сброс
        response = self.client.get('/api/articles/')
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

## Тестирование CRUD

```python
class ArticleCRUDTestCase(APITestCase):

    def setUp(self):
        self.user = User.objects.create_user('user', password='pass')
        self.other_user = User.objects.create_user('other', password='pass')
        self.article = Article.objects.create(
            title='Original', content='Content', author=self.user
        )
        self.list_url   = reverse('article-list')
        self.detail_url = reverse('article-detail', kwargs={'pk': self.article.pk})

    # --- GET список ---
    def test_list_unauthenticated(self):
        response = self.client.get(self.list_url)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(len(response.data['results']), 1)

    def test_list_returns_correct_fields(self):
        response = self.client.get(self.list_url)
        article = response.data['results'][0]
        self.assertIn('id', article)
        self.assertIn('title', article)
        self.assertNotIn('private_notes', article)  # скрытое поле

    # --- GET один объект ---
    def test_retrieve_article(self):
        response = self.client.get(self.detail_url)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(response.data['title'], 'Original')

    def test_retrieve_not_found(self):
        url = reverse('article-detail', kwargs={'pk': 9999})
        response = self.client.get(url)
        self.assertEqual(response.status_code, status.HTTP_404_NOT_FOUND)

    # --- POST создание ---
    def test_create_authenticated(self):
        self.client.force_authenticate(user=self.user)
        data = {'title': 'New Article', 'content': 'New content', 'category': None}
        response = self.client.post(self.list_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(Article.objects.count(), 2)
        self.assertEqual(response.data['title'], 'New Article')

    def test_create_unauthenticated(self):
        data = {'title': 'New Article', 'content': 'New content'}
        response = self.client.post(self.list_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)

    def test_create_invalid_data(self):
        self.client.force_authenticate(user=self.user)
        data = {'title': '', 'content': 'Content'}  # пустой title
        response = self.client.post(self.list_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        self.assertIn('title', response.data)  # ошибка именно в title

    # --- PUT/PATCH обновление ---
    def test_update_owner(self):
        self.client.force_authenticate(user=self.user)
        data = {'title': 'Updated', 'content': 'Updated content'}
        response = self.client.put(self.detail_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.article.refresh_from_db()
        self.assertEqual(self.article.title, 'Updated')

    def test_partial_update(self):
        self.client.force_authenticate(user=self.user)
        response = self.client.patch(
            self.detail_url, {'title': 'Only Title Changed'}, format='json'
        )
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.article.refresh_from_db()
        self.assertEqual(self.article.title, 'Only Title Changed')

    def test_update_not_owner(self):
        self.client.force_authenticate(user=self.other_user)
        data = {'title': 'Hacked', 'content': 'Hacked'}
        response = self.client.put(self.detail_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_403_FORBIDDEN)

    # --- DELETE ---
    def test_delete_owner(self):
        self.client.force_authenticate(user=self.user)
        response = self.client.delete(self.detail_url)
        self.assertEqual(response.status_code, status.HTTP_204_NO_CONTENT)
        self.assertEqual(Article.objects.count(), 0)

    def test_delete_not_owner(self):
        self.client.force_authenticate(user=self.other_user)
        response = self.client.delete(self.detail_url)
        self.assertEqual(response.status_code, status.HTTP_403_FORBIDDEN)
        self.assertEqual(Article.objects.count(), 1)  # не удалилось
```

## Запуск тестов

```bash
# Все тесты
python manage.py test

# Конкретное приложение
python manage.py test myapp

# Конкретный файл
python manage.py test myapp.tests.test_articles

# Конкретный класс
python manage.py test myapp.tests.test_articles.ArticleCRUDTestCase

# Конкретный тест
python manage.py test myapp.tests.test_articles.ArticleCRUDTestCase.test_create_authenticated

# С покрытием (pip install coverage)
coverage run manage.py test
coverage report
coverage html  # HTML-отчёт в htmlcov/
```

## Шпаргалка

```
Тестировать эндпоинты через HTTP?
  → APITestCase + self.client

Авторизоваться быстро без пароля?
  → self.client.force_authenticate(user=self.user)

Авторизоваться через токен?
  → self.client.credentials(HTTP_AUTHORIZATION='Token ...')

Сбросить авторизацию?
  → self.client.force_authenticate(user=None)

Тестировать view в изоляции (без роутера)?
  → APIRequestFactory

Тестировать только логику сериализатора?
  → Напрямую: ArticleSerializer(data=...) + is_valid()

Проверить что объект реально изменился в БД?
  → obj.refresh_from_db() затем assertEqual
```