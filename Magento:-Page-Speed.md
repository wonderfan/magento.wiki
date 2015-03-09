### Clean database logs

    SET foreign_key_checks = 0;
    TRUNCATE dataflow_batch_export;
    TRUNCATE dataflow_batch_import;
    TRUNCATE log_customer;
    TRUNCATE log_quote;
    TRUNCATE log_summary;
    TRUNCATE log_summary_type;
    TRUNCATE log_url;
    TRUNCATE log_url_info;
    TRUNCATE log_visitor;
    TRUNCATE log_visitor_info;
    TRUNCATE log_visitor_online;
    TRUNCATE report_viewed_product_index;
    TRUNCATE report_compared_product_index;
    TRUNCATE report_event;
    TRUNCATE index_event;
    TRUNCATE catalog_compare_item;
    SET foreign_key_checks = 1;
    
    php -f shell/log.php clean
    
### Use cache

    File System => APC => Memcached => Redis cache => Varnish cache
    
### MySQL optimization

    query_cache_type = 1
    query_cache_size = 32M
    query_cache_limit=2M

### Use Magento performance modules

    [varnish](http://www.magentocommerce.com/magento-connect/pagecache-powered-by-varnish.html)