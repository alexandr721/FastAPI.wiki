1. Path Parameters (параметры пути)
Передаются в адресе, обычно обязательные.

from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
