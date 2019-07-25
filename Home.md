public class RetrofitService {

    public  <S> S createService(Class<S> serviceClass) {
        return retrofit.create(serviceClass);
    }

    private static RetrofitService retrofitClient;
    private Retrofit retrofit;

    private RetrofitService() {
        //enabling logs for service request/ responses
        HttpLoggingInterceptor httpLoggingInterceptor = new HttpLoggingInterceptor();
        httpLoggingInterceptor.setLevel(HttpLoggingInterceptor.Level.BASIC);

        //adding custom header config
        OkHttpClient okHttpClient = new OkHttpClient.Builder()
                .addInterceptor(httpLoggingInterceptor)
                .build();

        //gson for json serialization
        Gson gson = new GsonBuilder()
                .setLenient()
                .create();

        //initializing retrofit service instance
        retrofit = new Retrofit.Builder()
                .baseUrl("http://gravityinfotech.in.nf/barber/api/")
                .addConverterFactory(GsonConverterFactory.create(gson))
                .client(okHttpClient)
                .build();
    }

    static synchronized RetrofitService getInstance() {
        if (retrofitClient == null) {
            retrofitClient = new RetrofitService();
        }
        return retrofitClient;
    }

}
