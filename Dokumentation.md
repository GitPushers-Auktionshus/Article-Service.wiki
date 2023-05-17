# Article-Service Dokumentation

**Article-service** håndterer artikler i vores auktionshus. Herunder at tilføje, slette og opdatere disse. Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/auth/`

## API Endpoints

### [POST] /Articleservice/[addArticle](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#L41)

Kræver authorization. 

Tilføjer en artikel til databasen

Modtager et JSON-dokument med denne format:
```
{
	"Name": "string",
	"NoReserve": bool,
	"EstimatedPrice": int,
	"Description": "string",
	"Category": "string",
	"Sold": bool,
	"AuctionhouseID": "string",
	"SellerID": "string",
	"MinPrice": ing,
	"BuyerID": "string",
}
```

### [DELETE] /Articleservice/[deleteArticle/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL50C12-L50C12)

Kræver authorization. 


### [GET] /Articleservice/[getArticle/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL57C4-L57C4)

### [GET] /Articleservice/[getAll](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL64C5-L64C5)

### [PUT] /Articleservice/[addArticleImage/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL72C8-L72C8)

Kræver authorization. 


### [PUT] /Articleservice/[removeImage/{id}/{image_id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL97C6-L97C6)

Kræver authorization. 


### [PUT] /Articleservice/[updatePrice/{id}/{price}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL105C4-L105C4)

Kræver authorization. 


### [PUT] /Articleservice/[updateSold/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL113C8-L113C8)

Kræver authorization. 



