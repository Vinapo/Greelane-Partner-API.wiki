## Instant Search

`richanchor.com/alezaaSearcher/?f=json&q=&psize=&request_id=&u_id=`

```
f: json/jsonp
q: query
request_id: client id for matching reponse record
psize: page size (10,20...) 
u_id: user_id (optional)
```

Return:
```
{
  "id": "bf867eaf",
  "input": {
    "request_id": "1234567",
    "query": "nha",
    "page": 1,
    "pageSize": 20
  },
  "output": [
    {
      "type": "Books",
      "items": [
        {
          "id": 19827,
          "isbn": "99896479-5bba-423b-b6f6-f9e0243f33e9",
          "title": "Nhà giả kim",
          "author": "Paulo Coelho",
          "tags": "Văn học,Giả tưởng - Huyền bí,Nhã Nam,Mới \u0026 Nổi bật,#hero,Văn học #hero,Kinh điển",
          "image": "https://d8d7kwv9ol3wm.cloudfront.net/19820/Images/cover.jpg",
          "type": "book"
        }
      ]
   }
]
}

```

### Create link to Alezaa

`https://read.alezaa.com/?sid=`

```
sid: get sid from search result: response.outputs[0].items[n].id
```