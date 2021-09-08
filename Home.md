Welcome to the koreanair wiki!
<link rel='stylesheet' href='/include/template/default/bootstrap/css/bootstrap.min.css' type='text/css' media='all'/>

<link rel='stylesheet' href='/include/template/default/css/font-awesome.min.css' type='text/css' />


  
<script src="/include/template/default/js/jquery.validate.min.js" type="text/javascript"></script>
<script src="/include/template/default/bootstrap/js/bootstrap.min.js" type="text/javascript"></script>

<script>
    jQuery(document).ready(function($){   
        
        $('#searchText').bind('keyup', function() {  
            var checkmore = 0;
            var searchString = $(this).val();
            $(".bbakjs li").each(function(index, value) {
                currentName = $(value).text()
                if( currentName.toUpperCase().indexOf(searchString.toUpperCase()) > -1) {
                   $(value).show();
                } else {
                    $(value).hide();
                }
            });            
            
        }); 
        $( document ).scroll(function() {
                var height = $(window).scrollTop();
                if(height > 50){
                        $('.bot_header,#menumobile').addClass('fixmenu');
                }else{
                        $('.bot_header,#menumobile').removeClass('fixmenu');
                }
        });
    });

</script>
<script type="text/javascript">
	var script = document.createElement('script');
	script.setAttribute('src', 'https://www.google.com/recaptcha/api.js');
	script.setAttribute('type', 'text/javascript');
	document.getElementsByTagName('head')[0].appendChild(script);
</script>
<script>window.___gcfg={lang:"vi"},function([Eva Air](http://evaair-vn.com/)){var e=document.createElement("script");e.type="text/javascript",e.async=!0,e.src="https://apis.google.com/js/platform.js";var t=document.getElementsByTagName("script")[0];t.parentNode.insertBefore(e,t)}()</script><script>jQuery(document).ready(function($){$("#topslider").bxSlider({pager:!1})})</script><script>jQuery(document).ready(function($){$("#disMenu").click(function(){$("#showMenu").slideToggle()}),$("#menumobile ul li").click(function(){$(this).children("ul").stop(!0,!1,!0).slideToggle(300)})})</script><script>jQuery(document).ready(function($){if($("#back-to-top").length){var o=function(){$(window).scrollTop()>300?$("#back-to-top").addClass("show"):$("#back-to-top").removeClass("show")};o(),$(window).on("scroll",function(){o()}),$("#back-to-top").on("click",function(o){o.preventDefault(),$("html,body").animate({scrollTop:0},700)})}})</script><script>jQuery(document).ready(function($){$("#ticket_slide").bxSlider({pager:!1,minSlides:1,maxSlides:5,slideWidth:250,slideMargin:0,moveSlides:5,speed:2000,auto: true,pause: 7000})})</script>
<!--Start of Tawk.to Script-->
<!--Start of Tawk.to Script-->
<script type="text/javascript">
var Tawk_API=Tawk_API||{}, Tawk_LoadStart=new Date();
(function([korean air](http://korean-air.biz/)){
var s1=document.createElement("script"),s0=document.getElementsByTagName("script")[0];
s1.async=true;
s1.src='https://embed.tawk.to/5b0cafff10b99c7b36d46694/1ct2c9830';
s1.charset='UTF-8';
s1.setAttribute('crossorigin','*');
s0.parentNode.insertBefore(s1,s0);
})([vé máy bay đi mỹ](https://korean-air.biz/ve-may-bay-di-my));
</script>
<!--End of Tawk.to Script-->
<style>
    #back-to-top {
    position: fixed;
    bottom: 90px;}
</style>
