Simply copy and paste this code in the **Custom Styles** section of the Neater Bookmarks Options page.

Custom Google-style scrollbars in popup (by [evanshultz](https://github.com/evanshultz)):

    ::-webkit-scrollbar {
    width: 9px;
    background: #eee;
    }
    ::-webkit-scrollbar-thumb {
    background-color: rgba(0,0,0,0.2);
    border-top: 1px solid rgba(0,0,0,0.1);
    border-bottom: 1px solid rgba(0,0,0,0.07);
    border-left: 1px solid rgba(0,0,0,0.1);
    }

Larger font size (by [cheeaun](https://gist.github.com/cheeaun)):

    body, #search input, #edit-dialog input {font-size: 14px;}
    .dialog-text {font-size: 15px;}