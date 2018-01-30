The result:

 ![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/icp2.1.png)


Then, just input the State and the city, The weather and temp will show:

 ![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/icp2.2.png)


The code:

HTML:

Fiest, create some text input and a button to input the city name:
Dont forget to give a id to each input.

    City<input type="text"  ng-model="endlocation" id="endlocation" /><br/>

    <button id="btn" ng-click="getWeather()"> Show Weather </button>


And add a title to show the weather:
    <h2>The Weather in {{startlocation}}, {{endlocation}} is</h2>


Those two input are for the result:


    Weather: <input type="text" id="weather"><br/><br/>
    Temp: <input type="text" id="temp">F
    
Then is the script part:

Script :

First find the api for the weather and put the temp and weather into a set:

    `angular.module('GoogleDirection', [])`
        `.controller('googlemapoutput', function ($scope) {`
            `var map;`
            `var mapOptions;`
            `var directionsDisplay = new google.maps.DirectionsRenderer({`
                `draggable: true`
            `});`
            `var directionsService = new google.maps.DirectionsService();`
            `$scope.initialize = function () {`


Then, put everything in a and b:


            .controller('weatherctrl', function($scope, $http) {

            $scope.getWeather = function() {
                var a=document.getElementById('startlocation').value;
                var b=document.getElementById('endlocation').value;
                $http.get('https://api.wunderground.com/api/36b799dc821d5836/conditions/q/'+a+'/'+b+'.json').success(function(data) {
                    console.log(data);


And then, put the value in a and b to the input we create before to show the result:

 `temp = data.current_observation.temp_f;`
                    `weather = data.current_observation.weather;`
                    `document.getElementById('weather').value=weather;`
                    `document.getElementById('temp').value=temp;`

Then the result will work.