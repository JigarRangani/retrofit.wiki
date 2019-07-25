public class NetworkRepository {
    private static final String TAG = "NetworkRepository";

    private static NetworkRepository networkRepository;

    public static NetworkRepository getInstance() {
        if (networkRepository == null) {
            networkRepository = new NetworkRepository();
        }
        return networkRepository;
    }

    private APIService apiService;

    public NetworkRepository() {
        RetrofitService retrofitService = RetrofitService.getInstance();
        apiService = retrofitService.createService(APIService.class);
    }


   
    public LiveData<SignUpResponseModel> addServiceBarber(String barberId, String title, String charge, String time, String discription, String img) {
        final MutableLiveData<SignUpResponseModel> signUpResponse = new MutableLiveData<>();

//pass it like this
        File file = new File(img);
        RequestBody requestFile =
                RequestBody.create(MediaType.parse("multipart/form-data"), file);

// MultipartBody.Part is used to send also the actual file name
        MultipartBody.Part body =
                MultipartBody.Part.createFormData("image", file.getName(), requestFile);
        RequestBody BarberId =
                RequestBody.create(MediaType.parse("text/plain"), barberId);
        RequestBody Title =
                RequestBody.create(MediaType.parse("text/plain"), title);
        RequestBody Charge =
                RequestBody.create(MediaType.parse("text/plain"), charge);
        RequestBody Time =
                RequestBody.create(MediaType.parse("text/plain"), time);
        RequestBody Discription =
                RequestBody.create(MediaType.parse("text/plain"), discription);


        apiService.addService(BarberId, Title, Charge, Time, Discription, body).enqueue(new Callback<SignUpResponseModel>() {
            @Override
            public void onResponse(Call<SignUpResponseModel> call, Response<SignUpResponseModel> response) {
                if (response.isSuccessful()) {
                    Log.e(TAG, "onResponse: " + response.body().toString());
                    signUpResponse.setValue(response.body());
                }
            }

            @Override
            public void onFailure(Call<SignUpResponseModel> call, Throwable t) {
                signUpResponse.setValue(null);
            }
        });
        return signUpResponse;
    }
  public LiveData<SignUpResponseModel> editProfile(String name, String mobile, String address, String barberId, String img) {
        final MutableLiveData<SignUpResponseModel> signUpResponse = new MutableLiveData<>();

//pass it like this
      MultipartBody.Part body = null;
      if (!img.equals("")) {
          File file = new File(img);
          RequestBody requestFile =
                  RequestBody.create(MediaType.parse("multipart/form-data"), file);

// MultipartBody.Part is used to send also the actual file name
         body  =
                  MultipartBody.Part.createFormData("image", file.getName(), requestFile);
      }


        RequestBody BarberId =
                RequestBody.create(MediaType.parse("text/plain"), barberId);
        RequestBody Name =
                RequestBody.create(MediaType.parse("text/plain"), name);
        RequestBody Mobile =
                RequestBody.create(MediaType.parse("text/plain"), mobile);
        RequestBody Address =
                RequestBody.create(MediaType.parse("text/plain"), address);

        if (!img.equals("")) {
            apiService.editProfile(Name, Mobile, Address, BarberId, body).enqueue(new Callback<SignUpResponseModel>() {
                @Override
                public void onResponse(Call<SignUpResponseModel> call, Response<SignUpResponseModel> response) {
                    if (response.isSuccessful()) {
                        Log.e(TAG, "onResponse: " + response.body().toString());
                        signUpResponse.setValue(response.body());
                    }
                }

                @Override
                public void onFailure(Call<SignUpResponseModel> call, Throwable t) {
                    signUpResponse.setValue(null);
                }
            });
        }else {
            apiService.editProfile(Name, Mobile, Address, BarberId).enqueue(new Callback<SignUpResponseModel>() {
                @Override
                public void onResponse(Call<SignUpResponseModel> call, Response<SignUpResponseModel> response) {
                    if (response.isSuccessful()) {
                        Log.e(TAG, "onResponse: " + response.body().toString());
                        signUpResponse.setValue(response.body());
                    }
                }

                @Override
                public void onFailure(Call<SignUpResponseModel> call, Throwable t) {
                    signUpResponse.setValue(null);
                }
            });
        }
        return signUpResponse;
    }

   
}
