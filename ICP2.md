The result:

 ![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/icp2.1.png)


Then, just input the State and the city, The weather and temp will show:

 ![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/icp2.2.png)


The code:
HTML:
```<div ng-app="weather" ng-controller="weatherctrl">```
    ```State&nbsp<input type="text"  ng-model="startlocation" id="startlocation"/><br/>```
    ```City&nbsp&nbsp&nbsp<input type="text"  ng-model="endlocation" id="endlocation" /><br/>```
    ```<button id="btn" ng-click="getWeather()"> Show Weather </button>```
    ```<br/>```
    ```<br/>```
    ```<h2>The Weather in {{startlocation}}, {{endlocation}} is</h2>```
    ```<br/>```
    ```Weather: <input type="text" id="weather"><br/><br/>```
    ```Temp: <input type="text" id="temp">F```
    
    ```<div class="weatherModule">```
        ```<p class="currentConditions" ng-bind-html-unsafe="currentweather.html"></p>```
        ```<div class="currentIcon" ng-bind-html-unsafe="currentIcon.html"></div>```
    ```</div>```
```</div>```

Script :
`<script>`
    `angular.module('GoogleDirection', [])`
        `.controller('googlemapoutput', function ($scope) {`
            `var map;`
            `var mapOptions;`
            `var directionsDisplay = new google.maps.DirectionsRenderer({`
                `draggable: true`
            `});`
            `var directionsService = new google.maps.DirectionsService();`
            `$scope.initialize = function () {`
                `var pos = new google.maps.LatLng(0, 0);`
                `var mapOptions = {`
                    `zoom: 3,`
                    `center: pos`
                `};`
                `map = new google.maps.Map(document.getElementById('map-canvas'),`
                    `mapOptions);`
            `};`
            `$scope.calcRoute = function () {`
                `var end = document.getElementById('endlocation').value;`
                `var start = document.getElementById('startlocation').value;`
                `var request = {`
                    `origin: start,`
                    `destination: end,`
                    `travelMode: google.maps.TravelMode.DRIVING`
                `};`

                `directionsService.route(request, function (response, status) {`
                    `if (status == google.maps.DirectionsStatus.OK) {`
                        `directionsDisplay.setMap(map);`
                        `directionsDisplay.setDirections(response);`
                        `console.log(status);`
                    `}`
                `});`
            `};`
            `google.maps.event.addDomListener(window, 'load', $scope.initialize);`
        `});`

`</script>`

