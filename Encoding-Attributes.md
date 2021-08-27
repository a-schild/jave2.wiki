To limit CPU usage to 1 or more threads (cores) use this:

    EncodingAttributes attrs= new EncodingAttributes();
    attrs.setDecodingThreads(2);
    attrs.setEncodingThreads(2);