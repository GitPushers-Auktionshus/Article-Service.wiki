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
	"EstimatedPrice": double,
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

Sletter en artikel fra databasen. Kræver et artikel ID for at kunne udføre kommandoen.


### [GET] /Articleservice/[getArticle/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL57C4-L57C4)

Returnerer en specifik artikel baseret på det artikel ID som man sender med.


### [GET] /Articleservice/[getAll](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL64C5-L64C5)

Returnerer en liste over alle artikler i databasen.


### [PUT] /Articleservice/[addArticleImage/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL72C8-L72C8)

Kræver authorization. 

Tilføjer et billede til en artikel. Billedet skal være i formatet .PNG eller .JPEG. Derudover skal der vedsendes et artikel ID, så systemet ved, hvilken artikel billedet skal vedhæftes.


### [PUT] /Articleservice/[removeImage/{id}/{image_id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL97C6-L97C6)

Kræver authorization. 

Sletter et billede fra en artikel. Der skal bruges et artikel ID og et billede ID, så systemet ved hvilket billede der skal slettes og fra hvilken artikel.


### [PUT] /Articleservice/[updatePrice/{id}/{price}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL105C4-L105C4)

Kræver authorization. 

Opdaterer den estimerede pris på en artikel. Der skal bruges et artikel ID og en pris (integer), for at kunne tilgå dette endpoint. Derfor vil artiklen med matchende ID få opdateret sin estimerede pris.


### [PUT] /Articleservice/[updateSold/{id}](https://github.com/GitPushers-Auktionshus/Article-Service/blob/b89635555437d0161e4a9465f822860661eb2852/ArticleServiceAPI/Controllers/ArticleServiceController.cs#LL113C8-L113C8)

Kræver authorization. 

Opdaterer om en artikel er solgt eller ej. Finder artiklen ud fra det artikel ID, der bliver sendt med. Hvis artiklen er sold=TRUE, bliver den sat til sold=FALSE og omvendt. 



