URL Encoded Data is a Javascript library for converting an array into a
URL. This could be useful for passing geographic requests using GeoJSON
arrays.

<code>

    //The JS Array format of the example given above
      var arr = {
            'name':"Binny",
            'year':2007,
            'quote':"Hello, World!",
            'os':['Windows','Linux','Mac'],
            'software':{
                    'editor':"vi",
                    'audio':"xmms",
                    'video':"vlc"
            }
      }
    var data = ued_encode(arr);

</code>

Results in:

<code>

    http://www.example.com/get_data.php?name=Binny&year=2007&
    quote=Hello%2C+World%21&os[]=Windows&os[]=Linux&os[]=Mac&
    software[editor]=vi&software[audio]=xmms&software[video]=vlc

</code>

[Ajaxian: UED - URL Encoded Data](http://ajaxian.com/archives/ued-url-encoded-data)
