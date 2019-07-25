public interface APIService {
    @Multipart
    @POST("barber/Service")
    Call<SignUpResponseModel> addService(@Part("barber_id") RequestBody id,
                                         @Part("title") RequestBody title,
                                         @Part("charge") RequestBody charge,
                                         @Part("time") RequestBody time,
                                         @Part("description") RequestBody description,
                                         @Part MultipartBody.Part image
    );

    @Multipart
    @POST("barber/EditProfile")
    Call<SignUpResponseModel> editProfile(@Part("full_name") RequestBody name,
                                          @Part("mobile") RequestBody mobile,
                                          @Part("address") RequestBody address,
                                          @Part("barber_id") RequestBody barber_id,
                                          @Part MultipartBody.Part image
    );
    @Multipart
    @POST("barber/EditProfile")
    Call<SignUpResponseModel> editProfile(@Part("full_name") RequestBody name,
                                          @Part("mobile") RequestBody mobile,
                                          @Part("address") RequestBody address,
                                          @Part("barber_id") RequestBody barber_id
    );

    @Multipart
    @POST("barber/AddPhoto")
    Call<SignUpResponseModel> addPhoto(@Part("barber_id") RequestBody id,
                                       @Part MultipartBody.Part image
    );

   

}
