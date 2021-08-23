1.  Add modules dropdown
custom/include/language/en_us.lang.php

`<?php`

    GLOBALS['app_list_strings']['record_type_display_sanxuat'] = array(
        'gt_chuongtrinh' => 'Sản xuất phim',
        'gt_sx_gameshow' => 'Sản xuất GameShow',
    );

    $GLOBALS['app_list_strings']['parent_sanxuat'] = array(
        'gt_chuongtrinh' => 'Sản xuất phim',
        'gt_sx_gameshow' => 'Sản xuất GameShow',
    );

    ?>

2. Create custom flex relate field
Add in vardefs.php

  `'parent_name' =>
  array (
    'required' => false,
    'source' => 'non-db',
    'name' => 'parent_name',
    'vname' => 'LBL_FLEX_RELATE',
    'type' => 'parent',
    'massupdate' => 0,
    'no_default' => false,
    'comments' => '',
    'help' => '',
    'importable' => 'true',
    'duplicate_merge' => 'disabled',
    'duplicate_merge_dom_value' => '0',
    'audited' => false,
    'inline_edit' => true,
    'reportable' => true,
    'unified_search' => false,
    'merge_filter' => 'disabled',
    'len' => 25,
    'size' => '20',
    'options' => 'parent_sanxuat',
    'studio' => 'visible',
    'type_name' => 'parent_type',
    'id_name' => 'parent_id',
    'parent_type' => 'record_type_display_sanxuat',
  ),
  'parent_type' =>
  array (
    'required' => false,
    'name' => 'parent_type',
    'vname' => 'LBL_PARENT_TYPE',
    'type' => 'parent_type',
    'massupdate' => 0,
    'comments' => '',
    'help' => '',
    'importable' => 'false',
    'duplicate_merge' => 'disabled',
    'duplicate_merge_dom_value' => 0,
    'reportable' => 0,
    'options' => 'parent_sanxuat',
    'unified_search' => false,
    'merge_filter' => 'disabled',
    'len' => 100,
    'dbType' => 'varchar',
    'studio' => 'hidden',
  ),
  'parent_id' =>
  array (
    'required' => false,
    'name' => 'parent_id',
    'vname' => 'LBL_PARENT_ID',
    'type' => 'id',
    'massupdate' => 0,
    'no_default' => false,
    'comments' => '',
    'help' => '',
    'importable' => 'true',
    'duplicate_merge' => 'disabled',
    'duplicate_merge_dom_value' => 0,
    'audited' => false,
    'inline_edit' => true,
    'reportable' => true,
    'unified_search' => false,
    'merge_filter' => 'disabled',
    'len' => 36,
    'size' => '20',
  ),`

3. Add custom function
Create custom/Extension/application/Ext/GetFlexRecords.php
    `<?php

    if (!defined('sugarEntry') || !sugarEntry) {
        die('Not A Valid Entry Point');
    }
    
    function getFlexRecords($params) {
        $parentBean = $GLOBALS['app']->controller->bean;
        $flexBean = BeanFactory::getBean($params['module']);
        $query = "SELECT $flexBean->table_name.*
                FROM $flexBean->table_name
               WHERE $flexBean->table_name.deleted=0
                 AND $flexBean->table_name.parent_type = '$parentBean->module_name'
                 AND $flexBean->table_name.parent_id = '$parentBean->id'";
        return $query;
    }`

4. Add Sub-panel
Create custom/Extension/modules/gt_gameshow/Ext/Layoutdefs
    `<?php

    $layout_defs["gt_gameshow"]["subpanel_setup"]["gt_hauky_gt_gameshow"] = array (
      'order' => 100,
      'module' => 'gt_hauky',
      'subpanel_name' => 'default',
      'sort_order' => 'asc',
      'sort_by' => 'id',
      'title_key' => 'LBL_GT_HAUKY_GT_SX_GAMESHOW_TITLE',
      'get_subpanel_data' => 'function:getFlexRecords',
      'function_parameters' => array('import_function_file' => 'custom/Extension/application/Ext/GetFlexRecords.php', 'module' => 
  'gt_hauky'),
      'top_buttons' =>
      array (
        0 =>
        array (
          'widget_class' => 'SubPanelTopButtonQuickCreate',
        ),
      ),
    );`