Main code:

That is the api part:


` var handler = $http.get("http://numbersapi.com/"+ placeEntered +"/" + searchQuery + "/date?json" );
                handler.success(function (data) {

                    if (data != null) {

                    document.getElementById("text").innerHTML=data.text;
                    }

                })`


Since get the information we need, show them to the div named "text" in html




The result:

Open the serve first:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/8.1.PNG)



Search the month and day:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/8.2.PNG)



When input the month and day, it will shows what happened in history:



![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/8.3.PNG)







