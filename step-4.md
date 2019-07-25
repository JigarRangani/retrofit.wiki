public class SignUpResponseModel {

    @SerializedName("ResponseCode")
    private Long mResponseCode;
    @SerializedName("ResponseData")
    private SignUpResponseData mSignUpResponseData;
    @SerializedName("ResponseText")
    private String mResponseText;



    public Long getResponseCode() {
        return mResponseCode;
    }

    public void setResponseCode(Long responseCode) {
        mResponseCode = responseCode;
    }

    public SignUpResponseData getResponseData() {
        return mSignUpResponseData;
    }

    public void setResponseData(SignUpResponseData signUpResponseData) {
        mSignUpResponseData = signUpResponseData;
    }

    public String getResponseText() {
        return mResponseText;
    }

    public void setResponseText(String responseText) {
        mResponseText = responseText;
    }

    @NonNull
    @Override
    public String toString() {
        return PrettyPrinter.print(this);
    }
}