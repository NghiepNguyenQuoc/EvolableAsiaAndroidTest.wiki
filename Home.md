Android Developer interview test Before starting this test… Make sure that you can see and download default_flag.png:
https://drive.google.com/open?id=0B3v7ryQRGfI2MUktenZvX1h0WUU

Rules You MUST use Android Studio as IDE. You can use ~120 minutes for coding test. You can search any information on the Internet if you need. But DON’T copy code from other website. You can use any API level to develop your project. Programming Language: Java/Kotlin.

Testing Start Android Project and create Empty Activity Make screens including components below, as much as you can in the time limit. A List Country Screen: A ListView displays countries list. Each country item have name, capital, population, area, and a ImageView load it’s flag. SearchView for search country.

A Country Detail Screen: A ImageView load the flag. TextView displays name, capital, population, …

You should decide the UI design by yourself. Try to make user easy to view country information as well as using search function.

You should use following APIs: URL: https://restcountries.eu/rest/v2/all (Get all countries) URL: https://restcountries.eu/rest/v2/name/{name} (Search by country name. It can be the native name or partial name) URL: https://restcountries.eu/rest/v2/name/{name}?fullText=true (Search by country full name) URL: https://restcountries.eu/rest/v2/alpha/{code} (Search by ISO 3166-1 2-letter or 3-letter country code)

Ex: https://restcountries.eu/rest/v2/name/jp https://restcountries.eu/rest/v2/name/japan?fullText=true https://restcountries.eu/rest/v2/alpha/vnm

Method: GET After the API call, if succeeded to fetch/search list countries, you should show countries list on screen, otherwise show alert for letting user know that request was failed. When user click on country item, you should open Country Detail Screen then fill country informations into that screen.

Note We want to know how much you can implement UI & Logic speedy and correctly. If you know some useful library for Android Development, please feel free to use. If It’s hard to load .svg into ImageView by this time, you can load default_flag.png instead.