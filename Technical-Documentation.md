
# 1. Data Binding

* Interpolation
* Property binding
* Two-way data binding

# 2. Ionic Native / Cordova plugin

G00376679 use 
* [cordova-plugin-browsertab, @ionic-native/browser-tab](https://ionicframework.com/docs/native/browser-tab)
provides an interface to in-app browser tabs that exist on some mobile platforms, specifically Custom Tabs on Android (including the Chrome Custom Tabs implementation), and SFSafariViewController on iOS.

* [@ionic/storage](https://ionicframework.com/docs/angular/storage)
provide native storage of variables in Android and iOS

# 3. Http Client

G00376679 consumed [TMDB API](https://www.themoviedb.org/documentation/api) to get movie data.

### What is TMDB's API?
> The API service is for those of you interested in using our movie, TV show or actor images and/or data in your application. Our API is a system we provide for you and your team to programmatically fetch and use our data and/or images.

Example of http call:

```

    getPolularMovieLists() {
    let url = https://api.themoviedb.org/3/movie/popular?api_key=${apikey}&language=en-US&page=1;
    return this.http.get(url);
    }

```


# 4. Data Persistence

G00376679 perform local data persistence by storing user watchlist in localstorage

* Get Watchlist

`  this.storage.get('watchlist').then((val: any[]) => `

* Set Watchlist

`  this.storage.set('watchlist', this.watchlist).then(()=>{ `

