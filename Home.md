Sku字段中有图片，需自行实现

在点击时触发
~~~
upload_spec_field 
upload_spec_index  
~~~
两个值会有变化


例如

~~~
think_vue_media($vue,"
if(app.upload_spec_field == 'sku'){
    for(let i in dd){
        if(dd[i] && dd[i].url){
            this.form[this.upload_spec_field][this.upload_spec_index].img = dd[i].url;   
            return;       
        } 
    }   
}"," 
    this.selected_media_use_muit = false; 
");
~~~