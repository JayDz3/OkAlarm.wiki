AlarmNotification: 

package com.idesign.okalarm;

import android.app.Notification;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.app.TaskStackBuilder;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.media.RingtoneManager;
import android.net.Uri;
import android.os.Bundle;
import android.service.notification.NotificationListenerService;
import android.support.v4.app.NotificationCompat;
import android.support.v4.app.NotificationManagerCompat;
import android.support.v4.app.RemoteInput;

import com.idesign.okalarm.Interfaces.OnBootListener;

import java.time.LocalDate;

public class AlarmNotification extends BroadcastReceiver {
  private static final String TAG = "MyAlarmNotification";
  public static final String DESCRIPTION = "alert alarms";
  public static final String CHANNEL_ID = "101";
  public static final int ALARM_REQUEST_CODE = 101;
  public static final String EXTRA_COLD_BOOT = "extra.cold";


  public AlarmNotification() { }

  @Override
  public void onReceive(Context context, Intent intent) {
    String title = "Alarm!";
    String content = "Click here";
    if (intent != null && intent.getExtras() != null) {
      Bundle extras = intent.getExtras();
      boolean isColdBoot = extras.getBoolean(EXTRA_COLD_BOOT);
      if (isColdBoot) {
        createNotificationChannel(context);
      }
    }
  }

  public void createNotificationChannel(Context context) {
    String CHANNEL_ID = "101";
    CharSequence name =  TAG;
    String description = DESCRIPTION;
    int importance = NotificationManager.IMPORTANCE_DEFAULT;
    NotificationChannel channel = new NotificationChannel(CHANNEL_ID, name, importance);
    channel.setDescription(description);
    NotificationManager notificationManager = context.getSystemService(NotificationManager.class);
    notificationManager.createNotificationChannel(channel);

    Uri alarmSound = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);

    Intent intent = new Intent(context.getApplicationContext(), MainActivity.class);
    intent.putExtra(EXTRA_COLD_BOOT, true);
    intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK);

    PendingIntent pendingIntent = PendingIntent.getActivity(context, 101, intent, PendingIntent.FLAG_UPDATE_CURRENT);

    NotificationCompat.Builder builder = new NotificationCompat.Builder(context, AlarmNotification.CHANNEL_ID)
    .setContentText("Click here")
    .setSound(alarmSound)
    .setSmallIcon(R.mipmap.ic_launcher_round)
    .setPriority(NotificationCompat.PRIORITY_DEFAULT)
    .setAutoCancel(true)
    .setContentIntent(pendingIntent);

    NotificationManagerCompat manager = NotificationManagerCompat.from(context);
    manager.notify(ALARM_REQUEST_CODE, builder.build());
  }
}

AlarmReceiver:

package com.idesign.okalarm;

import android.app.PendingIntent;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.media.Ringtone;
import android.media.RingtoneManager;
import android.net.Uri;
import android.os.Bundle;

import com.idesign.okalarm.Interfaces.OnAlarmRing;

public class AlarmReceiver extends BroadcastReceiver {

  private static OnAlarmRing mListener;
  private static Ringtone ringtone;
  private static final String EXTRA_COLD_BOOT = "extra.cold";

  public AlarmReceiver() {}

  public AlarmReceiver(OnAlarmRing listener) {
    setListener(listener);
  }
  private void setListener(OnAlarmRing listener) {
    if (mListener == null) {
      mListener = listener;
    }
  }

  @Override
  public void onReceive(Context context, Intent intent) {
    if (mListener != null) {
      mListener.onRing(ringtone);
    } else {
      Intent mainIntent = new Intent(context.getApplicationContext(), MainActivity.class);
      mainIntent.putExtra(EXTRA_COLD_BOOT, true);
      mainIntent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK);
      context.startActivity(mainIntent);
      // AlarmNotification mNotification = new AlarmNotification();
      // mNotification.createNotificationChannel(context);
    }
  }

  public void setRingtone(Context context, Ringtone tone) {
    if (tone == null) {
      Uri alarmUri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_ALARM);
      ringtone = RingtoneManager.getRingtone(context, alarmUri);
    } else {
      ringtone = tone;
    }
  }

  public Ringtone getRingtone() {
    return ringtone;
  }
}

public class MainActivity extends AppCompatActivity implements AlarmFragment.OnAlarmSet,
AlarmItemListener,
OnAlarmRing,
PuzzleFragment.OnPuzzleListener,
OnBootListener {

  FragmentManager mFragmentManager;
  AlarmFragment newFragment;
  PuzzleFragment puzzleFragment;
  FloatingActionButton fab;

  private RecyclerView recyclerView;
  private FormattedTimesAdapter adapter;

  private AlarmManager alarmManager;
  private List<Ringtone> mRingtones;
  Ringtone mRingtone;
  Intent intent;
  PendingIntent pendingIntent;

  private AlarmReceiver mAlarmReceiver;
  private AlarmNotification mAlarmNotifier;

  private List<Long> times;
  private List<FormattedTime> formattedTimes;
  private FormattedTimesViewModel viewModel;

  public static final String EXTRA_FRAGMENT_INT = "extra.fragment.integer";
  public static final String EXTRA_HOUR = "extra.hour";
  public static final String EXTRA_MINUTE = "extra.minute";
  public static final String EXTRA_AM_PM = "extra.ampm";
  public static final String EXTRA_RAW_TIME = "extra.rawtime";
  public static final String EXTRA_COLD_BOOT = "extra.cold";
  private int mFragment_int = -1;
  private int _hour;
  private int _minute;
  private String _am_pm;
  private long _rawtime;
  private boolean isCold = false;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    Intent getIntent = getIntent();
    if (getIntent != null) {
      showToast("INTENT NOT NULL");
    }
    recyclerView = findViewById(R.id.main_recycler_view);
    fab = findViewById(R.id.main_fab);
    fab.setOnClickListener(l -> setFragment());

    formattedTimes = new ArrayList<>();
    times = new ArrayList<>();
    mRingtones = new ArrayList<>();

    alarmManager = (AlarmManager) getSystemService(Context.ALARM_SERVICE);
    mFragmentManager = getSupportFragmentManager();

    adapter = new FormattedTimesAdapter(formattedTimes, MainActivity.this);
    DividerItemDecoration itemDecoration = new DividerItemDecoration(recyclerView.getContext(), DividerItemDecoration.VERTICAL);
    recyclerView.setLayoutManager(new LinearLayoutManager(this));
    recyclerView.addItemDecoration(itemDecoration);
    recyclerView.setAdapter(adapter);

    RingtoneManager ringtoneManager = new RingtoneManager(MainActivity.this);
    Cursor cursor = ringtoneManager.getCursor();

    while (cursor.moveToNext()) {
      int currentPos = cursor.getPosition();
      mRingtones.add(ringtoneManager.getRingtone(currentPos));
    }

    viewModel = ViewModelProviders.of(this).get(FormattedTimesViewModel.class);
    final Observer<List<FormattedTime>> itemObserver = items -> MainActivity.this.setViewModel(adapter, items);
    viewModel.getItems().observe(this, itemObserver);
    mAlarmReceiver = new AlarmReceiver(MainActivity.this);

    if (savedInstanceState != null) {
      getValuesFromBundle(savedInstanceState);
      if (alarmIsActive()) {
        goToPuzzleFragment();
        return;
      }
      toggleView();
    } else {
      CharSequence message = getMessageText(getIntent);
      if (message != null) {
        isCold = true;
        if (mAlarmReceiver.getRingtone() == null) {
          setDefaultAlarm();
        }
        mAlarmReceiver.getRingtone().play();
        goToPuzzleFragment();
        return;
      }
      isCold = false;
      toggleView();
    }
  }

  private CharSequence getMessageText(Intent intent) {
    //String KEY_TEXT_REPLY = "key.text.reply";

    Bundle remoteInput = intent.getExtras();
    if (remoteInput != null) {
      boolean isColdd = remoteInput.getBoolean(EXTRA_COLD_BOOT);
      if (isColdd) {
        return "MESSAGE";
      }
    }
    return null;
  }