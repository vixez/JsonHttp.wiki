# Options

## Setting options
You can pass on options to the GET/POST/PUT/DELETE function.
For example:

            JsonHttp.Options options = new JsonHttp.Options()
            {

                AllowAutoRedirect = true,
                DefaultRequestHeaders = new Dictionary<string, string>(),
                AddMediaTypeWithQualityHeadersJson = true,
                UseLocationHeaderForRedirects = true
            };

Then you can add the options at the end:

            WordOfTheDay wotd = await JsonHttp.Get<WordOfTheDay>(new Uri("http://urban-word-of-the-day.herokuapp.com/today"), options);


## AllowAutoRedirect
This allows to follow redirect responses

## AddMediaTypeWithQualityHeadersJson
Adds an accept header of "application/json" 