public class BarberModel extends AndroidViewModel {

    private MediatorLiveData<SignUpResponseModel> signUpResponseModel;
    private MediatorLiveData<SignUpResponseModel> SMSResponseModel;
    private MediatorLiveData<SignUpResponseModel> NotiResponseModel;
    private MediatorLiveData<SignUpResponseModel> addPhotoModel;
    private MediatorLiveData<SignUpResponseModel> appointStatus;
    private MediatorLiveData<SignUpResponseModel> editProfileModel;
    private MediatorLiveData<ServiceResponseListModel> serviceResponseListModel;
    private MediatorLiveData<AppointmentListResponse> mAppointmentListResponse;
    private MediatorLiveData<AppointmentListResponse> mDetailListResponse;
    private MediatorLiveData<ClientListResponse> clientListResponse;
    NetworkRepository networkRepository;
    public BarberModel(@NonNull Application application) {
        super(application);
        networkRepository = NetworkRepository.getInstance();
        signUpResponseModel = new MediatorLiveData<>();
        signUpResponseModel.setValue(null);
        serviceResponseListModel = new MediatorLiveData<>();
        serviceResponseListModel.setValue(null);
        mAppointmentListResponse = new MediatorLiveData<>();
        mAppointmentListResponse.setValue(null);
        clientListResponse = new MediatorLiveData<>();
        clientListResponse.setValue(null);
        SMSResponseModel = new MediatorLiveData<>();
        SMSResponseModel.setValue(null);
        NotiResponseModel = new MediatorLiveData<>();
        NotiResponseModel.setValue(null);
        addPhotoModel = new MediatorLiveData<>();
        addPhotoModel.setValue(null);
        mDetailListResponse = new MediatorLiveData<>();
        mDetailListResponse.setValue(null);
        appointStatus = new MediatorLiveData<>();
        appointStatus.setValue(null);
        editProfileModel = new MediatorLiveData<>();
        editProfileModel.setValue(null);
    }

    public MediatorLiveData<SignUpResponseModel> getSignUpResponseModel() {
        return signUpResponseModel;
    }

    public MediatorLiveData<ServiceResponseListModel> getServiceResponseListModel() {
        return serviceResponseListModel;
    }

    public MediatorLiveData<ClientListResponse> getClientListResponse() {
        return clientListResponse;
    }

    public MediatorLiveData<SignUpResponseModel> getSMSResponseModel() {
        return SMSResponseModel;
    }

    public MediatorLiveData<SignUpResponseModel> getNotiResponseModel() {
        return NotiResponseModel;
    }

    public MediatorLiveData<SignUpResponseModel> getAddPhotoModel() {
        return addPhotoModel;
    }

    public MediatorLiveData<AppointmentListResponse> getmDetailListResponse() {
        return mDetailListResponse;
    }

    public MediatorLiveData<SignUpResponseModel> getAppointStatus() {
        return appointStatus;
    }

    public MediatorLiveData<SignUpResponseModel> getEditProfileModel() {
        return editProfileModel;
    }

    public void addNewService(String barberId, String title, String charge, String time, String discription, String img){
        signUpResponseModel.addSource(networkRepository.addServiceBarber(barberId, title, charge, time, discription, img), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel signUpResponseModel2) {
                signUpResponseModel.setValue(signUpResponseModel2);
            }
        });
    }
    public void editProfile(String name, String mobile, String address, String barberId,String img){
        editProfileModel.addSource(networkRepository.editProfile(name, mobile, address, barberId, img), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel signUpResponseModel) {
                editProfileModel.setValue(signUpResponseModel);
            }
        });
    }

    public void addNewPhoto(String barberId,String img){
        addPhotoModel.addSource(networkRepository.addPhotoBarber(barberId, img), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel signUpResponseModel2) {
                addPhotoModel.setValue(signUpResponseModel2);
            }
        });
    }
    public void getServiceList(BarberServiceRequest barberServiceRequest){
        serviceResponseListModel.addSource(networkRepository.getServiceList(barberServiceRequest), new Observer<ServiceResponseListModel>() {
            @Override
            public void onChanged(ServiceResponseListModel serviceResponseListModel2) {
                serviceResponseListModel.setValue(serviceResponseListModel2);
            }
        });
    }
    public void getDetailAppointment(BarberServiceRequest barberServiceRequest){
        mDetailListResponse.addSource(networkRepository.getDeatailOfAppointment(barberServiceRequest), new Observer<AppointmentListResponse>() {
            @Override
            public void onChanged(AppointmentListResponse serviceResponseListModel2) {
                mDetailListResponse.setValue(serviceResponseListModel2);
            }
        });
    }
    public void getClientList(BarberServiceRequest barberServiceRequest){
        clientListResponse.addSource(networkRepository.getClinetList(barberServiceRequest), new Observer<ClientListResponse>() {
            @Override
            public void onChanged(ClientListResponse serviceResponseListModel2) {
                clientListResponse.setValue(serviceResponseListModel2);
            }
        });
    }

    public MediatorLiveData<AppointmentListResponse> getBarberResponseModel() {
        return mAppointmentListResponse;
    }

    public void getAppointmentList(GetAppointmentRequest getAppointmentRequest) {
        mAppointmentListResponse.addSource(networkRepository.getAppointMentDetail(getAppointmentRequest), new Observer<AppointmentListResponse>() {
            @Override
            public void onChanged(AppointmentListResponse barberResponseModel2) {
                mAppointmentListResponse.setValue(barberResponseModel2);
            }
        });
    }
 public void getStatusAppoint(Appointment getAppointmentRequest) {
     appointStatus.addSource(networkRepository.setStausApi(getAppointmentRequest), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel barberResponseModel2) {
                appointStatus.setValue(barberResponseModel2);
            }
        });
    }

    public void setSMSStatus(BarberServiceRequest barberServiceRequest){
        SMSResponseModel.addSource(networkRepository.setSmStatus(barberServiceRequest), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel signUpResponseModel) {
                SMSResponseModel.setValue(signUpResponseModel);
            }
        });
    }
    public void setNotiStatus(BarberServiceRequest barberServiceRequest){
        SMSResponseModel.addSource(networkRepository.setNotitatus(barberServiceRequest), new Observer<SignUpResponseModel>() {
            @Override
            public void onChanged(SignUpResponseModel signUpResponseModel) {
                SMSResponseModel.setValue(signUpResponseModel);
            }
        });
    }
}
