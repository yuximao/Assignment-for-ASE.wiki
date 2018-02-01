## name: yuxi mao

## number:19

Program Link:

https://github.com/yuximao/Assignment-for-ASE/tree/master/ICP3



## Objective:
1.Create your own necessary keys (Edamam and IBM Watson text to speech API’s) to complete assignment 

2.Makean application using *url-1 to display following info:Calories and Total Weight 

3.and also use Watson Text to speech api using url-2 to speak out the searched keyword


## Feature:

Using API to find information for food and using api to get text to speech.


Start the page here:
![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/3-1.png)

And input some food name, it will shows the calories and weight:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/3-2.png)

Click the button, it will read the information for you!

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/3-3.png)


## Step:

Firstly is to connect the api to get the calories and weight from the api page.


` $scope.recipelist = new Array();`
    `$scope.mostRecentReview;`
    `$scope.findRecipe = function () {`
        `//var end = document.getElementById('endlocation').value;`
        `alert( "hello" + $scope.recipe );`
        `$http.get( 'https://api.edamam.com/api/nutrition-data?app_id=75f5536d&app_key=9cbca8c1b883f711971f2172d238d018&ingr=' + $scope.recipe ).success( function (data1) {`
            `console.log( data1 );`
                `$scope.recipelist[0]= {`

                    `"calories": data1.calories,`
                    `"totalWeight": data1.totalWeight,`

                `}`




Then, change the html page to make sure the information in last step can shows in our page.


` <div class="project-item" >`
                                    `<li ng-repeat="r in recipelist">`
                                        `<h4 class="widget-title">Calries: {{r.calories}}</h4>`
                                        `<h4 class="widget-title">totalWeight: {{r.totalWeight}}</h4>`

                                        `<div class="partition-wrap">`
                                            `<div class="partition2">`
                                                `<a href="{{r.totalWeight}}"> {{r.url}}</a></div>`
                                        `</div>`


And take a button with ng-click:


                                `<button ng-click="abc()">Click me</button>`


Then write the function to let the button move to the audio page.


` $scope.abc=function(){`
                `window.location="https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=4e7f4eb1-0e00-4593-9cd4-ff9520069671&password=fiHzsGINDxhw&text="+$scope.recipe+" have "+data1.calories+" calories and "+data1.totalWeight+" weight "`
            `}`




## Configuration

Firstly down the source code

Then sign up and get the key and password for each api

then connect to the api with our app

then show the food and their calories and weight at out page




## Limitation

Must using the correct key and password

need to know how to use the ng-click


## Reference

http://www.runoob.com/angularjs/ng-ng-click.html





