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
![Adding copyright information](https://github.com/oxygenxml/com.oxygenxml.webhelp.responsive.custom.footer/blob/master/resources/doc/img/WH-XSLT-customization-copyright-info.png)

The XSLT stylesheet that generates the main page is located in: `com.oxygenxml.webhelp.responsive\xsl\mainFiles\createMainPage.xsl`. This XSLT stylesheet declares the `copy_template` mode that processes the main page template to expand its components. The main page template declares a component for the footer section that looks like this:
```
<div class=" footer-container text-center ">
  <whc:include_html href="${webhelp.fragment.footer}"/>
</div>
```
For our use case, we'll use the `com.oxygenxml.webhelp.xsl.createMainPage` extension point. This extension point allows you to specify a customization XSLT stylesheet that will override the default processing. 
To implement our use case, the extension XSLT stylesheet will add a template for overriding the processing of the placeholder for the footer section.
```
<xsl:template match="*:div[contains(@class, 'footer-container')]" mode="copy_template">
  <!-- Apply the default processing -->
  <xsl:next-match/>
    
  <!-- Add a div containing the copyright information -->
  <div class="copyright_info">        
      <xsl:choose>
          <!-- Adds the start-end years if they are defined -->
          <xsl:when test="exists($toc/*:topicmeta/*:bookrights/*:copyrfirst) and 
                              exists($toc/*:topicmeta/*:bookrights/*:copyrlast)">
              <span class="copyright_years">
                 &#xa9;<xsl:value-of select="$toc/*:topicmeta/*:bookrights/*:copyrfirst"/>
                       -<xsl:value-of select="$toc/*:topicmeta/*:bookrights/*:copyrlast"/>
              </span>
          </xsl:when>
            
          <!-- Adds only the first year if last is not defined. -->
          <xsl:when test="exists($toc/*:topicmeta/*:bookrights/*:copyrfirst)">
              <span class="copyright_years">
                 &#xa9;<xsl:value-of select="$toc/*:topicmeta/*:bookrights/*:copyrfirst"/>
              </span>
          </xsl:when>
      </xsl:choose>
        
      <xsl:if test="exists($toc/*:topicmeta/*:bookrights/*:bookowner/*:organization)">
          <span class="organization">
              <xsl:text> </xsl:text><xsl:value-of 
                   select="$toc/*:topicmeta/*:bookrights/*:bookowner/*:organization"/>
              <xsl:text>. All rights reserved.</xsl:text>
          </span>
      </xsl:if>
  </div>
</xsl:template>
```
To modify the footer for all page types of the WebHelp Responsive output(search, indexterms, topic, and main page) we'll use the above customization for the following extension points:
* **com.oxygenxml.webhelp.xsl.dita2webhelp** - extension point to override the XSLT stylesheet (dita2webhelp.xsl) that produces an HTML file for each DITA topic.
* **com.oxygenxml.webhelp.xsl.createMainPage* - extension point to override the XSLT stylesheet (createMainPage.xsl) that produces the WebHelp Responsive main HTML page (index.html).
* **com.oxygenxml.webhelp.xsl.createSearchPage* - extension point to override the XSLT stylesheet (createSearchPage.xsl) that produces the WebHelp Responsive search HTML page (search.html).
* **com.oxygenxml.webhelp.xsl.createIndexTermsPage* - extension point to override the XSLT stylesheet (createIndextermsPage.xsl) that produces the WebHelp Responsive index terms HTML page (indexterms.html).

## Use-Case 2: WebHelp XSLT-Parameter extension point to control if generation time is displayed in the output

Another possible customization for the main page is to add the generation time in its footer. You can use an XSLT-Parameter extension point to control if this customization is active or not. 
![Adding generation date](https://github.com/oxygenxml/com.oxygenxml.webhelp.responsive.custom.footer/blob/master/resources/doc/img/WH-XSLT-customization-gen-date.png)

To add this functionality we'll change the extension plugin by:
* In the XSLT customization stylesheet declare the `webhelp.footer.add.generation.time` parameter and modify the template by adding the next XSLT code at the end.

* Edit the plugin.xml file to specify the `com.oxygenxml.webhelp.xsl.dita2webhelp.param`, com.oxygenxml.webhelp.xsl.createMainPage.param, com.oxygenxml.webhelp.xsl.createSearchPage.param, com.oxygenxml.webhelp.xsl.createIndextermsPage.param extension points and a custom parameter file by adding the following line:

* Create a custom parameter file (for example, params.xml). It should look like this:
```
<dummy>
    <param name="webhelp.footer.add.generation.time" 
        expression="${webhelp.footer.add.generation.time}"
        if="webhelp.footer.add.generation.time"/>    
</dummy>
```

In this case, you can use the next extension points:
To add this functionality we'll use the next XSLT-Parameter extension points: 
*  - to pass parameters to the stylesheet specified using the `com.oxygenxml.webhelp.xsl.dita2webhelp` extension point.
* `com.oxygenxml.webhelp.xsl.createMainPage.param` - to pass parameters to the stylesheet specified using the `com.oxygenxml.webhelp.xsl.createMainPage` extension point.
* `com.oxygenxml.webhelp.xsl.createSearchPage.param` - to pass parameters to the stylesheet specified using the `com.oxygenxml.webhelp.xsl.createSearchPage` extension point.
* `com.oxygenxml.webhelp.xsl.createIndextermsPage.param` - to pass parameters to the stylesheet specified using the `com.oxygenxml.webhelp.xsl.createIndexTermsPage` extension point.


