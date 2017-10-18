# REST API(Ver 2.0.0)
First, running and open http://localhost:8080/swagger-ui.html on browser

## Socket API
|api|method|role|response(JSON)|
|---|---|---|---|
|/party/guest|POST|send guest info|{"age":나이, "gender":성별(male/female), "nation":국가, "date":여행일자, "theme":여행주제, "attraction":여행지|
|/party/guest|GET|get guest infos(for admin)|Guest 데이터의 리스트|
