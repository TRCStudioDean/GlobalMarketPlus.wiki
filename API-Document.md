This document mainly introduces the usage of APIs in the open part of the plugin jar.  
Package: `studio.trc.bukkit.globalmarketplus.api`  

---

# Compass
- [**GlobalMarket.java**](https://github.com/TRCStudioDean/GlobalMarketPlus/wiki/API-Document#GlobalMarket)
- [**Merchant.java**](https://github.com/TRCStudioDean/GlobalMarketPlus/wiki/API-Document#Merchant)
- [**Mailbox.java**](https://github.com/TRCStudioDean/GlobalMarketPlus/wiki/API-Document#Mailbox)
- [**APIUtils.java**](https://github.com/TRCStudioDean/GlobalMarketPlus/wiki/API-Document#APIUtils)

---

## GlobalMarket
**studio.trc.bukkit.globalmarketplus.api.GlobalMarket:**  
- Use `GlobalMarket.getGlobalMarket()` to get instance.
```
    /**
     * Reload market data.
     */
    public void reloadMarket();
    
    /**
     * Save market data.
     */
    public void saveMarket();
    
    /**
     * Perform self inspection on all merchandises (filter out all expired merchandises)
     */
    public void checkMerchandises();
    
    /**
     * Get amount of merchandises
     * @return 
     */
    public int getAmountOfMerchandises();
    
    /**
     * Get amount of merchandises of target merchant.
     * @param uuid Merchant's UUID
     * @return 
     */
    public int getAmountOfMerchandises(UUID uuid);
    
    /**
     * Generate a new UID.
     * @return 
     */
    public long makeUID();
    
    /**
     * Save a merchandise's data.
     * @param uid Merchandise's UID
     * @param newKey 
     * @return 
     */
    public boolean saveMerchandise(long uid, String newKey);
    
    /**
     * Remove a merchandise
     * @param uid Merchandise's UID
     * @return Whether successful
     */
    public boolean removeMerchandise(long uid);
    
    /**
     * Remove all merchandise
     * @return Whether successful
     */
    public boolean removeAllMerchandises();
    
    /**
     * Download merchandise data to local directory
     * @param file File instance
     * @param uid Merchandise's UID
     * @return Whether successful
     */
    public boolean download(File file, long uid);
    
    /**
     * Upload merchandise data to local directory
     * @param json Merchandise's meta data (JSON)
     * @param rewrite When the merchandise does not exist, should it be rewritten to enter the database.
     * @return Whether successful
     */
    public boolean upload(JSONObject json, boolean rewrite);
    
    /**
     * Add a new merchandise(instance) to global market.
     * @param merchandise
     * @return 
     */
    public boolean addMerchandise(Merchandise merchandise);

    /**
     * Add a new merchandise into global market.
     * @param ownerUUID Merchandise owner's UUID
     * @param ownerName Merchandise owner's name
     * @param item ItemStack instance
     * @param merchandiseType Merchandise's type 
     * @param uploadTime System milliseconds of upload time
     * @param expireTime System milliseconds of expire time
     * @param price Price/Deposit
     * @param currency Currency unit
     * @param taxed Taxed amount
     * @return Merchandise instance
     */
    public Merchandise addMerchandise(UUID ownerUUID, String ownerName, ItemStack item, MerchandiseType merchandiseType, long uploadTime, long expireTime, double price, GlobalMarketEconomy currency, double taxed);

    /**
     * Add a new auction into global market.
     * @param ownerUUID Merchandise owner's UUID
     * @param ownerName Merchandise owner's name
     * @param item ItemStack instance
     * @param merchandiseType Merchandise's type 
     * @param uploadTime System milliseconds of upload time
     * @param expireTime System milliseconds of expire time
     * @param price Price/Deposit
     * @param currency Currency unit
     * @param taxed Taxed amount
     * @return Auction instance
     */
    public Auction addAuction(UUID ownerUUID, String ownerName, ItemStack item, MerchandiseType merchandiseType, long uploadTime, long expireTime, double price, GlobalMarketEconomy currency, double taxed);
    
    /**
     * Get merchandise by UID.
     * @param uid
     * @return 
     */
    public Merchandise getMerchandise(long uid);
    
    /**
     * Get MerchantStore instance.
     * @param merchant
     * @return 
     */
    public MerchantStore getMerchantStore(Merchant merchant);
    
    /**
     * Get all MerchantStore instances.
     * @return 
     */
    public List<MerchantStore> getMerchantStores();
    
    /**
     * Get all Merchandise instances.
     * @return 
     */
    public List<Merchandise> getMerchandises();
    
    /**
     * Get all Merchandise instances of a target player.
     * @param uuid Player's UUID
     * @return 
     */
    public List<Merchandise> getMerchandises(UUID uuid);
    
    
    /**
     * Get all Merchandise instances.
     * @param filter
     * @return 
     */
    public List<Merchandise> getMerchandises(Predicate<Merchandise> filter);
    
    /**
     * Get all Merchandise instances.
     * @return 
     */
    public Map<Long, Merchandise> getMerchandisesWithUID();
```