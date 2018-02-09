### Name: maoyuxi
### id:19

## Result

The main page:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.1.png)


Type the login name nad password:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.2.png)


The translate page:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.3.png)


You can select many different language here:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.4.png)


We use english to belar here:  



![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.5.png)


Try some english and it will translate:


![](https://github.com/yuximao/Assignment-for-ASE/blob/master/Picture/4.6.png)




## Code:
first cange the lofin information:


`if(userName.equals("yuxi") && password.equals("123")) {
                validationFlag = true;`


Then create the spinner:


` <Spinner
            android:id="@+id/spinner2"
            android:layout_span="8"
            android:layout_width="wrap_content"
            android:layout_height="60px"
            />`


Put the language name in strings.xml:


`<string-array name="planets_array">
    <item>Azerbaijan</item>
    <item>Albanian</item>
    <item>Amharic</item>
    <item>English</item>
    <item>Arabic</item>
    <item>Armenian</item>
    <item>Afrikaans</item>`



And then create the code for language after:


` <string-array name="code">

        <item>az</item>
        <item>sq</item>
        <item>am</item>
        <item>en</item>
        <item>ar</item>
        <item>hy</item>`



Then go back to the java page, 

connect the spinner with our strings:


`spinner = (Spinner) findViewById(R.id.spinner);

        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(this,
                R.array.planets_array, android.R.layout.simple_spinner_item);
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        spinner.setAdapter(adapter);

        spinner2 = (Spinner) findViewById(R.id.spinner2);
        spinner2.setAdapter(adapter);`



And then connect the select language to our code language:


`     String first;
        String second;

        first= getResources().getStringArray(R.array.code)[spinner.getSelectedItemPosition()];
        second=getResources().getStringArray(R.array.code)[spinner2.getSelectedItemPosition()];`



Then change the api link to input the code language:


` String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang="+first+"-"+second+"&[format=plain]&[options=1]&[callback=set]";`


Then, just run app.