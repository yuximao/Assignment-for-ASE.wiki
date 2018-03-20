### name:yuxi mao
### id:19
### team:5


## Steps&Results:

1.Create a new mongodb deployments:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.1.PNG)


2.Add a new Collection:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.3.PNG)


3.Add a new user for our database:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.4.PNG)


4.Find the link for the new database, make the new user name and the password instead of the <dbuser> and <password>:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.2.PNG)


Then put them to the mongo.js:

`var url = 'mongodb://yuxi:931022@ds131139.mlab.com:31139/icp9';`


5.Set the api part to save the data on the mlab data base in index.js:


`$scope.insertData = function(){
        console.log($scope.formData.lname);
        console.log($scope.formData.fname);
        console.log($scope.formData.email);
        console.log($scope.formData.password);
        console.log($scope.formData.cpassword);
        console.log($scope.formData.id);
        console.log($scope.formData.city);
        console.log($scope.formData.phone);
        var dataParams = {
            'fname' : $scope.fname,
            'lname' : $scope.lname,
            'email' : $scope.email,
            'pw' : $scope.pw,
            'id' : $scope.id,
            'city' : $scope.city,
            'phone' : $scope.phone

        };`

and in mongo.js:


`
var findUserwithPhone = function(db,callback) {
    var cursor = db.collection('demoase').find({"phone":"Sidrah"});
    cursor.each(function(err,doc) {
        assert.equal(err,null);
        if(doc != null)
        {
            console.log("phone:" + doc.phone);
            console.log("Last Name:" + doc.lname);
            console.log("city:" + doc.address.city);
        }
    });
}`



6. Then, open the page, and input the information:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.5.PNG)



7.After input, the new information will shows on the database:

![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/9.6.PNG)
