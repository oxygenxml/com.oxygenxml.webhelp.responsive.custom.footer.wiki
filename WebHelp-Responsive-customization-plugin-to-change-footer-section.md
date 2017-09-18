Sample WebHelp Responsive Customization plugin showing how you can use the [WebHelp Responsive XSLT-Import extension points](https://www.oxygenxml.com/doc/ug-editor/topics/whr-override-xslt-dita-xslt-import.html) to customize the main page.

In this sample, the footer of the WebHelp Responsive output is modified by adding copyright information extracted from the DITA bookmap or by adding the output generation time.

![Custom footer](https://github.com/radu-pisoi/com.oxygenxml.webhelp.responsive.custom.footer/blob/master/resources/doc/img/WH-XSLT-customization.png)

## Use Case 1: WebHelp XSLT-Import extension point to add copyright information extracted from DITA bookmap

Suppose you want to customize the WebHelp Responsive main page by adding information about the legal rights associated with the book in the footer (for example, copyright dates and owner). This information is specified in the bookmap:
```
<bookrights>            
  <copyrfirst>
    <year>2002</year>
  </copyrfirst>
  <copyrlast>
    <year>2017</year>
  </copyrlast>
  <bookowner>
    <organization>SyncRO Soft SRL</organization>                
  </bookowner>
</bookrights>
```
