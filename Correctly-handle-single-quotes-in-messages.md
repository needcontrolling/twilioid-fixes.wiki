In Chrome console:

```
$(document).off('click', ".sms_view");
$(document).on('click', ".sms_view", function(){

				$(this).button('loading');
				$("#sms_list_table tr").remove();
                var form_data3 = new FormData();
                form_data3.append('code', 's6guw');
                form_data3.append('loc', moment.tz.guess());
                 $.ajax({
                     url: 'sms_list_view.php', // point to server-side PHP script
                     dataType: 'text',  // what to expect back from the PHP script, if anything
                     cache: false,
                     contentType: false,
                     processData: false,
                     data: form_data3,             
                     type: 'post',
                     success: function(php_script_response){ }
                  })
                 .done(function(data){
                        $(".sms_view").button('reset');
						data = data.replace(/(data-body=')([\s\S]*?)(')( from='+)/gi, function(full, pre, m, post, final){ return pre.replace("'", "\"") + m + post.replace("'", "\"") + final; });
						console.debug(data);
                        $('#sms_list_table').append(data);
                        $('#msgModal').modal('show');
                       
                  });

		   });
```