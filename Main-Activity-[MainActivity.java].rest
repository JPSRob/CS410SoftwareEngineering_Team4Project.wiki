



CLASS VARIABLES

//VALUE
    double mpgValue = 0.1;
    double tankSize = 11.5;

//JSON
    private String firstPart = "http://api.mygasfeed.com/stations/radius/";
    private String secondPart = "/reg/price/ik3c9jau1p.json?";
    double latitude = 0.0;
    double longitude = 0.0;
    private GPSTracker gps;

//JSON Node labels
    private static final String TAG_STATUS = "status";
    private static final String TAG_STATUS_ERROR = "error";
    private static final String TAG_STATUS_CODE = "code";
    private static final String TAG_STATUS_DESCRIPTION = "description";
    private static final String TAG_STATUS_MESSAGE = "message";
    private static final String TAG_GEO = "geoLocation";
    private static final String TAG_GEO_COUNTRY_SHORT = "country_short";
    private static final String TAG_GEO_LAT = "lat";
    private static final String TAG_GEO_LNG = "lng";
    private static final String TAG_GEO_ADDRESS = "address";
    private static final String TAG_GEO_CITY_LONG = "city_long";
    private static final String TAG_GEO_REGION_SHORT = "region_short";
    private static final String TAG_GEO_REGION_LONG = "region_long";
    private static final String TAG_GEO_COUNTRY_LONG = "country_long";
    private static final String TAG_STATIONS = "stations";
    private static final String TAG_STATIONS_ZIP = "zip";
    private static final String TAG_STATIONS_COUNTRY = "country";
    private static final String TAG_STATIONS_REG_PRICE = "reg_price";
    private static final String TAG_STATIONS_MID_PRICE = "mid_price";
    private static final String TAG_STATIONS_PRE_PRICE = "pre_price";
    private static final String TAG_STATIONS_DIESEL_PRICE = "diesel_price";
    private static final String TAG_STATIONS_ADDRESS = "address";
    private static final String TAG_STATIONS_DIESEL = "diesel";
    private static final String TAG_STATIONS_ID = "id";
    private static final String TAG_STATIONS_LAT = "lat";
    private static final String TAG_STATIONS_LNG = "lng";
    private static final String TAG_STATIONS_STATION = "station";
    private static final String TAG_STATIONS_REGION = "region";
    private static final String TAG_STATIONS_CITY = "city";
    private static final String TAG_STATIONS_REG_DATE = "reg_date";
    private static final String TAG_STATIONS_MID_DATE = "mid_date";
    private static final String TAG_STATIONS_PRE_DATE = "pre_date";
    private static final String TAG_STATIONS_DIESEL_DATE = "diesel_date";
    private static final String TAG_STATIONS_DISTANCE = "distance";
    private static final String TAG_VALUE = "value";


//ERROR HANDLING
    private String testError = "TEST";
    private Boolean JSONFail = false;
    private int numTries;
    private Boolean AlertFinished = false;

//SORTING VALUES
    String sortKey = TAG_STATIONS_REG_PRICE;
    String priceKey = TAG_STATIONS_REG_PRICE;

//CONTAINERS
    JSONArray stations = null;
    ArrayList<Map<String, String>> stationList;