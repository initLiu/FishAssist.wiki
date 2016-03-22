`long[] clicks= new long[n];`

`

    @Override
    public void onClick(View v) {
        System.arraycopy(clicks, 1, clicks, 0, clicks.length-1);
        clicks[clicks.length-1] = SystemClock.uptimeMillis();
        if(clicks[0]>=(SystemClock.uptimeMillis()-900)){
	    Log.e("Test", "click");
        }
    }

`