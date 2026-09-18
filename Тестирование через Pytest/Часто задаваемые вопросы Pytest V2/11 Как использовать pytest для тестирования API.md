
```python
def test_api(client):
    response = client.get("/users")
    assert response.status_code == 200
```

👉 обычно через TestClient + фикстуры