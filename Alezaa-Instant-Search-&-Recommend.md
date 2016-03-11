## Instant Search

GET `//richanchor.com/alezaaSearcher/`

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


## Recommend

GET `//richanchor.com/web2alezaa/`

```
f: json/jsonp
action: recs
type: recommend/related/trending
maxRecs: number of result (10,20...)
uid: user id
```

Return:
```
{
  "input": {
    "site": "eva.vn",
    "id": -1
  },
  "outputs": [
    {
      "type": "recommend",
      "name": "Recommend",
      "recs": [
        {
          "id": 20443,
          "isbn": "755bd9a3-8fe4-4693-b0a3-8c58de07f85d",
          "title": "Tạp chí Đẹp 199",
          "author": "LeMedia",
          "tags": "tạp chí đẹp,báo - tạp chí,thời trang,ảnh",
          "image": "https://d1c35hlea84ze0.cloudfront.net/20376/Images/cover.jpg",
          "type": "magazine"
        }
      ]
    }
  ],
  "id": "2630743e"
}
```