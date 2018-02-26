ICP6

Yuxi mao

no.19


The code have too many file can`t upload, so i save as a zip.





## The main code:




Their to button on main page, one is for login, but you need to register first:


` <div id="topButtons">`
        `<button ion-button (click) = "signIn()">Sign In</button>`
        `<button ion-button (click) = "register()">Register</button>`
    `</div>`




Put the name in a array:


`public usernames: Array<any> = [];`
  
  `createPerson(firstName: string, lastName: string, username: string, password: string): void {`
  `const personRef: firebase.database.Reference = firebase.database().ref('/' + password + '/');`
      `personRef.set({ `
        `firstName, `
        `lastName,`
        `username`
      `})`
  `}`


Then, confirm the password is match or not and make shure email is correct:



`if (this.password.value != this.passwordC.value) {`
        `this.alert('Passwords do not Match');`
    `}`
    `else {`
        `this.fire.auth.createUserWithEmailAndPassword(this.user.value, this.password.value).then(data =>{`
            `console.log('got data ', data);`
            
            `this.usernames = this.user.value.split('@');`
            
            `this.createPerson(this.firstname.value, this.lastname.value, this.user.value, this.usernames[0]);`
            `this.alert('Registered!');`
        `})`
        `.catch(error =>{`
            `console.log('got an error', error);`
            `this.alert(error.message);`
        `});`


        `console.log('Would register user with ', this.user.value, this.password.value);`
    `}`




In the login page, find the email page and split by @:


`constructor( private fire: AngularFireAuth, public navCtrl: NavController, public navParams: NavParams) {`
  
    `this.email = fire.auth.currentUser.email;`
    `this.items = this.email.split('@');`
  
  `}`



Confirm the password:


`ionViewDidLoad() {`
    `console.log('ionViewDidLoad LoggedinPage');`
    
    `const personRef: firebase.database.Reference = firebase.database().ref('/'+ this.items[0] +'/');`
    
    `personRef.on('value', personSnapshot => {`
        `this.myPerson = personSnapshot.val();`
        `return false;`
    `});`




## The resure:



The main page, two button here:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/6.1.PNG)



Register first:

the eamil should be correct:



![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/6.3.PNG)



Then we can login now. using the acount we just add before:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/6.2.PNG)



Then we login. it will shows the information for us:



![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/6.4.PNG)



