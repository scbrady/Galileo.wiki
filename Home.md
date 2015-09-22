$('.module').click(function() {
   $(this).parent().find('.module').css('width', '40%');
   $(this).css('width', '85%');
});