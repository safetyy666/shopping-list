# shopping-list

using System.Text.Json;
using System.Text.Encodings.Web;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

string dataFile = Path.Combine(
    app.Environment.ContentRootPath,
    "items.json"
);

var jsonOptions = new JsonSerializerOptions
{
    WriteIndented = true,
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping
};

List<ShoppingItem> items = File.Exists(dataFile)
    ? JsonSerializer.Deserialize<List<ShoppingItem>>(
        File.ReadAllText(dataFile)
      ) ?? new List<ShoppingItem>()
    : new List<ShoppingItem>();

var locker = new SemaphoreSlim(1, 1);

async Task SaveItems()
{
    await File.WriteAllTextAsync(
        dataFile,
        JsonSerializer.Serialize(items, jsonOptions)
    );
}

// Получение всех товаров
app.MapGet("/api/items", async () =>
{
    await locker.WaitAsync();

    try
    {
        return Results.Ok(items);
    }
    finally
    {
        locker.Release();
    }
});

// Добавление товара
app.MapPost("/api/items", async (ShoppingItem item) =>
{
    if (string.IsNullOrWhiteSpace(item.Name))
        return Results.BadRequest("Введите название товара.");

    if (item.Quantity < 1 || item.Quantity > 999)
        return Results.BadRequest("Количество должно быть от 1 до 999.");

    await locker.WaitAsync();

    try
    {
        item.Id = items.Count == 0
            ? 1
            : items.Max(x => x.Id) + 1;

        item.Name = item.Name.Trim();
        item.IsPurchased = false;

        items.Add(item);

        await SaveItems();

        return Results.Ok(item);
    }
    finally
    {
        locker.Release();
    }
});

// Изменение товара
app.MapPut("/api/items/{id:int}", async (
    int id,
    ShoppingItem updated) =>
{
    if (string.IsNullOrWhiteSpace(updated.Name))
        return Results.BadRequest("Введите название товара.");

    if (updated.Quantity < 1 || updated.Quantity > 999)
        return Results.BadRequest("Неверное количество.");

    await locker.WaitAsync();

    try
    {
        var item = items.FirstOrDefault(x => x.Id == id);

        if (item == null)
            return Results.NotFound("Товар не найден.");

        item.Name = updated.Name.Trim();
        item.Quantity = updated.Quantity;

        await SaveItems();

        return Results.Ok(item);
    }
    finally
    {
        locker.Release();
    }
});

// Удаление товара
app.MapDelete("/api/items/{id:int}", async (int id) =>
{
    await locker.WaitAsync();

    try
    {
        var item = items.FirstOrDefault(x => x.Id == id);

        if (item == null)
            return Results.NotFound();

        items.Remove(item);

        await SaveItems();

        return Results.Ok();
    }
    finally
    {
        locker.Release();
    }
});

// Отметка купленного товара
app.MapPatch("/api/items/{id:int}/purchased", async (int id) =>
{
    await locker.WaitAsync();

    try
    {
        var item = items.FirstOrDefault(x => x.Id == id);

        if (item == null)
            return Results.NotFound();

        item.IsPurchased = !item.IsPurchased;

        await SaveItems();

        return Results.Ok(item);
    }
    finally
    {
        locker.Release();
    }
});

// Главная страница сайта
app.MapGet("/", () => Results.Content("""
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shopping List</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 30px 15px;
    font-family: Arial, sans-serif;
    background: #eef2f3;
    color: #333;
}

.container {
    max-width: 650px;
    margin: 40px auto;
    padding: 30px;
    background: white;
    border-radius: 16px;
    box-shadow: 0 5px 25px #00000012;
}

h1 {
    text-align: center;
    color: #285943;
}

.subtitle {
    text-align: center;
    color: #888;
}

form {
    display: flex;
    gap: 10px;
    margin: 30px 0;
}

input {
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 8px;
    min-width: 0;
}

#name {
    flex: 1;
}

button {
    padding: 11px 14px;
    border: none;
    border-radius: 8px;
    background: #285943;
    color: white;
    cursor: pointer;
}

button:hover {
    opacity: 0.85;
}

ul {
    list-style: none;
    padding: 0;
}

li {
    display: flex;
    align-items: center;
    gap: 9px;
    padding: 13px;
    margin: 10px 0;
    background: #f2f5f2;
    border-radius: 9px;
}

li span {
    flex: 1;
    overflow-wrap: anywhere;
}

.done span {
    text-decoration: line-through;
    color: gray;
}

.edit {
    background: #397a9e;
}

.delete {
    background: #d9534f;
}

#message {
    color: #d9534f;
    text-align: center;
}

footer {
    text-align: center;
    color: #aaa;
    margin-top: 30px;
}

@media(max-width: 520px) {
    form {
        flex-wrap: wrap;
    }

    #name {
        flex-basis: 100%;
    }

    li {
        flex-wrap: wrap;
    }
}
</style>
</head>

<body>

<div class="container">

<h1>🛒 Shopping List</h1>

<p class="subtitle">Мой список покупок</p>

<form id="form">
    <input
        id="name"
        type="text"
        maxlength="100"
        placeholder="Название товара"
        required
    >

    <input
        id="quantity"
        type="number"
        min="1"
        max="999"
        value="1"
        required
    >

    <button type="submit">Добавить</button>
</form>

<p id="message"></p>

<h2>Мои товары</h2>

<ul id="list"></ul>

<p id="empty">Пока список пуст.</p>

<footer>Shopping List © 2026</footer>

</div>

<script>
const form = document.getElementById("form");
const list = document.getElementById("list");
const message = document.getElementById("message");
const empty = document.getElementById("empty");

async function api(url, options = {}) {
    const response = await fetch(url, options);

    if (!response.ok) {
        const error = await response.text();
        throw new Error(error);
    }

    if (response.status === 204) return null;

    return response.json();
}

// Загрузка товаров
async function loadItems() {
    try {
        const items = await api("/api/items");

        list.replaceChildren();
        empty.hidden = items.length > 0;

        items.forEach(item => {
            const li = document.createElement("li");

            if (item.isPurchased) {
                li.classList.add("done");
            }

            const checkbox = document.createElement("input");
            checkbox.type = "checkbox";
            checkbox.checked = item.isPurchased;

            checkbox.addEventListener("change", async () => {
                try {
                    await api(
                        `/api/items/${item.id}/purchased`,
                        { method: "PATCH" }
                    );

                    loadItems();
                } catch (e) {
                    message.textContent = e.message;
                }
            });

            const span = document.createElement("span");
            span.textContent = item.name + " × " + item.quantity;

            // Изменение
            const edit = document.createElement("button");
            edit.textContent = "Изменить";
            edit.className = "edit";

            edit.onclick = async () => {
                const name = prompt("Новое название:", item.name);
                if (name === null) return;

                const quantity = prompt(
                    "Новое количество:",
                    item.quantity
                );

                if (quantity === null) return;

                try {
                    await api(`/api/items/${item.id}`, {
                        method: "PUT",
                        headers: {
                            "Content-Type": "application/json"
                        },
                        body: JSON.stringify({
                            name: name,
                            quantity: Number(quantity)
                        })
                    });

                    message.textContent = "";
                    loadItems();

                } catch (e) {
                    message.textContent = e.message;
                }
            };

            // Удаление
            const remove = document.createElement("button");
            remove.textContent = "Удалить";
            remove.className = "delete";

            remove.onclick = async () => {
                if (!confirm("Удалить товар?")) return;

                try {
                    await api(`/api/items/${item.id}`, {
                        method: "DELETE"
                    });

                    loadItems();

                } catch (e) {
                    message.textContent = e.message;
                }
            };

            li.append(checkbox, span, edit, remove);
            list.appendChild(li);
        });

    } catch (e) {
        message.textContent = e.message;
    }
}

// Добавление товара
form.addEventListener("submit", async (event) => {
    event.preventDefault();

    const name = document.getElementById("name").value;
    const quantity = Number(
        document.getElementById("quantity").value
    );

    try {
        await api("/api/items", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                name: name,
                quantity: quantity
            })
        });

        form.reset();
        document.getElementById("quantity").value = 1;

        message.textContent = "";

        loadItems();

    } catch (e) {
        message.textContent = e.message;
    }
});

loadItems();
</script>

</body>
</html>
""", "text/html; charset=utf-8"));

app.Run();

public class ShoppingItem
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Quantity { get; set; }
    public bool IsPurchased { get; set; }
}
