flowchart TD
    subgraph MasterData[主数据管理 Master Data Management]
        MD_Store[Store<br>门店]
        MD_SKU[SKU<br>商品]
        MD_Category[Category<br>商品类别]
        MD_Fixture[Fixture_Type<br>固定装置库]
        MD_Section[Section_Type<br>货架类型库]
        MD_DisplayGroup[HQ Display Group<br>总部陈列分组]
    end

    subgraph DigitalSpace[数字空间管理 Digital Space Management]
        DS_Import[导入CAD文件]
        DS_Planning[空间规划<br>定义货架位置、尺寸]
        DS_Physical[物理属性规划<br>选择Section_Type、层高、顶层超出等]
        DS_Business[业务属性规划<br>关联Display Group]
        DS_Generate[空间数据生成<br>发布后自动生成结构化数据]
        DS_Output[输出：货架数据、固定装置数据、布局版本、DisplayGroup关联]
    end

    subgraph Planogram[陈列图管理 Planogram Management]
        PG_HQDG[总部Display Group管理<br>创建/维护类目列表、主子类、黑白名单]
        PG_StoreDG[门店Display Group管理<br>自动继承+个性化配置+货架绑定]
        PG_StoreGroup[门店组管理<br>选择门店、关联Display Group、导出代表门店数据]
        PG_Nielsen[导出到Nielsen绘制母图<br>导入母图Planogram Master]
        PG_Algo[调用算法平台<br>基于库存/销量优化生成门店专属陈列图]
        PG_AdjustPlan[调整计划管理<br>批量生成陈列图、执行时间节点]
        PG_POGDesign[陈列图设计与优化<br>员工调整、版本管理、采纳申请]
        PG_WorkOrder[陈列图工单管理<br>门店执行反馈]
    end

    %% 数据流细节
    MD_Section -->|提供货架类型、尺寸、层配置| DS_Physical
    MD_Fixture -->|提供固定装置类型| DS_Physical
    MD_DisplayGroup -->|提供标准化Display Group| DS_Business

    DS_Import --> DS_Planning --> DS_Physical --> DS_Business --> DS_Generate
    DS_Generate --> DS_Output

    MD_Store --> PG_StoreGroup
    MD_SKU --> PG_StoreGroup
    MD_Category --> PG_HQDG

    PG_HQDG -->|作为模板自动生成| PG_StoreDG
    DS_Output -->|提供货架位置、尺寸、DisplayGroup关联| PG_StoreDG
    PG_StoreDG -->|绑定具体货架编号与数量| PG_StoreGroup

    PG_StoreGroup -->|导出代表门店商品数据| PG_Nielsen
    PG_Nielsen -->|导入母图| PG_StoreGroup

    PG_StoreGroup -->|提供门店组、Display Group、母图、代表门店数据| PG_Algo
    MD_Store_Item_Sale[Store_Item_Sale<br>门店商品销量] --> PG_Algo
    MD_Store_Item_Inventory[Store_Item_Inventory<br>门店商品库存] --> PG_Algo

    PG_Algo -->|生成门店专属陈列图| PG_POGDesign
    PG_StoreGroup --> PG_AdjustPlan
    PG_AdjustPlan --> PG_POGDesign

    PG_POGDesign -->|采纳后转为执行任务| PG_WorkOrder

    style MasterData fill:#f0f8ff
    style DigitalSpace fill:#f0fff0
    style Planogram fill:#fff0f8





    flowchart TD
    subgraph MasterData[Master Data Management]
        MD1[Store]
        MD2[SKU]
        MD3[Category]
        MD4[Store_Item_Relationship]
        MD5[Store_Item_Sale]
        MD6[Store_Item_Inventory]
        MD7[Fixture_Type]
        MD8[Section_Type]
    end

    subgraph DigitalSpace[Digital Space Management]
        DS1[Import CAD Files]
        DS2[Space Planning]
        DS3[Define Shelves: Position, Size, Attributes]
        DS4[Floor Plan Space Planning: Physical/Business/Coding]
        DS5[Space Data Generation: Shelves, Fixtures, Layout]
    end

    subgraph Planogram[Planogram Management]
        PG1[HQ Display Group Management]
        PG2[Store Display Group Management]
        PG3[Store Group Management]
        PG4[Adjustment Plan Management]
        PG5[Planogram Design & Optimization]
        PG6[Planogram Work Order Management]
    end

    MasterData -->|Provides Section_Type, Fixture_Type, DisplayGroup| DigitalSpace
    DigitalSpace -->|Generates Structured Space Data| Planogram
    MasterData -->|Provides SKU, Category, Store Data| Planogram
    Planogram -->|Integrates with Nielsen & Algorithms| External[External Systems: Nielsen, Algorithms]




    
