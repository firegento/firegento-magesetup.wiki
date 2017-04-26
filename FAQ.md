# Disable Tax Display on Category Pages

Create your own module with the following event observer config:

``` xml
            <magesetup_after_product_price>
                <observers>
                    <kitchenking>
                        <class>custom/observer</class>
                        <method>removeMageSetupPriceHint</method>
                    </kitchenking>
                </observers>
            </magesetup_after_product_price>
```

And this content for the corresponding ```Observer.php```
``` php
    /**
     * @mageEvent magesetup_after_product_price
     * 
     * @param type $event
     */
    public function removeMageSetupPriceHint($event)
    {
        if(in_array('catalog_category_view', Mage::app()->getLayout()->getUpdate()->getHandles()) || in_array('catalogsearch_result_index', Mage::app()->getLayout()->getUpdate()->getHandles()))
        {
            $obj = $event->getHtmlObj();
            $obj->setPrefix('');
            $obj->setHtml('');
            $obj->setSuffix('');
        }
    }
```