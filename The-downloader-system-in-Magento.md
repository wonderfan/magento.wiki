When you use the command line mage which is supported by mage.sh, it finds the php command to run the php scripts in the downloader directory.

The arguments in your mage command line, it is parsed by shell scripts to pass into Mage.php. The details of the command as following

``exec $PHP -C -q $INCARG -d output_buffering=1 -d variables_order=EGPCS \
    -d open_basedir="" -d safe_mode=0 -d register_argc_argv="On" \
    -d auto_prepend_file="" -d auto_append_file="" \
    $MAGE_ROOT_DIR/$MAGE_PHP_SCRIPT "$@"
``