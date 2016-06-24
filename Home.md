Welcome to the Linken-Jarale-StackOverflow wiki!

Discord Channel: https://discord.gg/nqRMe

`<div class="content">`
     `<form action="/comments" method="post">`
        `<input type="hidden" name="commentable_id" value="<%= params[:commentable_id] %>">`
        `<input type="hidden" name="commentable_type" value="<%= params[:commentable_type] %>">`
        `<input type="hidden" name="post_id" value="<%= params[:post_id]"`
        `<textarea name="content" cols="50" rows="5"></textarea><br>`
        `<input type="submit" value="add comment">`
     `</form>`
`</div>`