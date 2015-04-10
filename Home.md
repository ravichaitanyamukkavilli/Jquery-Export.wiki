# Welcome to the Jquery-Export wiki!

Using JsExport Plugin you can export your html table,Gridview,WebGrid to excel,doc,csv along with custom filename.
Also you can specify the format of the excel like header color,Alternate Row Color,txtalign,font and font color for header and rows as well.
Eg:

<html>
<head>
//This Plugin will work only on new browsers that support html5.
//Don't forget to add jquery reference,without it the plugin will not work.
//Use the below code only when paging is enabled
   $("#btn_export").click(function () {
                var status = false;
                var data = "";
                
                var table = $.ajax({
                    type: "POST",
                    context: document.body,
                    global: false,
                    async: false,
                    dataType: "json",
                  
                    contentType: "application/json; charset=utf-8",
                    url: "WebForm1.aspx/getDataq",
                    success: function (data) {
                        return data;
                    }
                }).responseText;
             table=$.parseJSON(table);

                $.jsExport({
                 type: 'doc',//type can be excel,doc,csv
                 paging: { //When enabled pagination enabled then go with this method
                     paging: true,
                     alternateRowColor: "#f6eded",
                     HeaderColor: "lightblue",
                     textalign: "left",
                     font: "bold 12px arial"
                 },
                 filename:new Date(year,mnth,day,hrs,mins,secs),
                 data: table,
             });

                $.jsExport({
                 type: 'doc',//type can be excel,doc,csv
                //Skip Paging when paging is not done.
                 filename:new Date(year,mnth,day,hrs,mins,secs),
                 data: $("#GridID").gethtml()//Pass the gridId or Table Id used to display data.
             });
                     
</head>
<body>
<form id="form1" runat="server">

// you must place the gridview or html table inside a div inorder to work properly.
    <div id="gridview">

        <asp:GridView runat="server" ID="grdview"></asp:GridView>
        </div>
        <asp:Button Text="export" runat="server" ID="btn_export" />
    </form>
</body>
</html>

///Below is the example for People using MVC.

  $(document).ready(function () {
        $.ajax({
            type: 'get',
            dataType: 'json',
            cache: false,
            url: '/Home/getData',
            data: "",
            success: function (response, textStatus, jqXHR) {
                call(response);
            },
            error: function (jqXHR, textStatus, errorThrown) {
                alert('Error - ' + errorThrown);
            }
        });
        function call(response) {
            $.jsExport({
                type: "excel",
                data: response,
                paging: {
                    paging: true,
                    alternateRowColor: "Red",
                    HeaderColor: "Brown",
                    font: "bold 10px arial",
                    textalign: "center",
                    headerFontColor: "White",
                    rowfontColor:"Green"
                },
                filename:'mydoc'
            });
        }
        
    });