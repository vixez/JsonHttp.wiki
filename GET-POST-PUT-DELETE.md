# GET/POST/PUT/DELETE
The options are optional in every request. If you do not provide options the default settings of HttpClient will be used.

## GET/DELETE

    WordOfTheDay wotd = await JsonHttp.Get<WordOfTheDay>(new Uri("http://urban-word-of-the-day.herokuapp.com/today"), options);

## POST/PUT

You can pass a string, HttpContent or a class. If you pass a class it will get converted to StringContent with the class and its values as JSON string.

**String**

    WordOfTheDay wotdPost = await JsonHttp.Post<WordOfTheDay>(new Uri(""), @" {""firstName"":""John"", ""lastName"":""Doe""} ", options);


**HttpContent**

    WordOfTheDay wotdPost = await JsonHttp.Post<WordOfTheDay>(new Uri(""), new StringContent("test"), options);


**Class**

    WordOfTheDay toPost = new WordOfTheDay()
    {
        word = "test",
        meaning = "something"
    };
    WordOfTheDay wotdPost = await JsonHttp.Post<WordOfTheDay>(new Uri(""), toPost, options);
