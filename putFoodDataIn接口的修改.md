```
    /**
     * food record 双表存入及更新接口
     *
     * @param vision      接口版本 当前为v1
     * @param macip       就是冰箱的ice_id
     * @param foodName    食物名称
     * @param uuid        官方卡或非官方卡的索引ID
     * @param comment     介绍
     * @param foodTime    食物存储时间
     * @param type        当前的操作是冷冻还是冷藏
     * @param opFlag      是首次存入还是续存
     * @param opDate      存入食物的时间
     * @param foodParent  食物的上一级父亲
     * @param foodPhoto   食物的照片链接
     * @param foodWeight  食物的重量
     * @param foodPercent 食物距离过期的百分比
     * @param taretWeight 皮重
     * @return 返回操作成功或者失败
     */
    @RequestMapping(value = "/foods/putFoodDataIn/{vision}/{macip}/{foodName}/{UUId}/{comment}/{foodTime}/{type}/{opFlag}/{opDate}/{foodphoto}/{foodWeight}/{foodParent}/{foodPercent}/{taretWeight}", method = RequestMethod.GET)
    public @ResponseBody
    ResponseEntity<?> putFoodData(
            @PathVariable("vision") String vision,
            @PathVariable("macip") String macip,
            @PathVariable("foodName") String foodName,
            @PathVariable("UUId") String uuid,
            @PathVariable("comment") String comment,
            @PathVariable("foodTime") Long foodTime,
            @PathVariable("type") Long type,
            @PathVariable("opFlag") Long opFlag,
            @PathVariable("opDate") Date opDate,
            @PathVariable("foodParent") Long foodParent,
            @PathVariable("foodphoto") String foodPhoto,
            @PathVariable("foodWeight") Long foodWeight,
            @PathVariable("foodPercent") double foodPercent,
            @PathVariable("taretWeight") Long taretWeight
    )
```