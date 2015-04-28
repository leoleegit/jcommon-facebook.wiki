# **1. FacebookSession **
_.postPhoto2Wall(RequestCallback callback, File file, String message, boolean start_upload) ;_

_.postVideo2Wall(RequestCallback callback, File file, String title, String description, boolean start_upload) ;_

_.postFeed2Wall(RequestCallback callback, String message, String link, String picture, String name, String caption, String description);_

_.postComment2Wall(RequestCallback callback, String post_id, String message);_

_.postPhoto2Wall(RequestCallback callback, File file, String message, String access_token, boolean start_upload);_

_.postVideo2Wall(RequestCallback callback, File file, String title, String description, String access_token, boolean start_upload) ;_

_.postFeed2Wall(RequestCallback callback, String message, String link, String picture, String name, String caption, String description, String access_token);_

_.postComment2Wall(RequestCallback callback, String post_id, String message, String access_token);_

_.deletePost4Wall(RequestCallback callback, String post_id);_

_.deleteComment4Wall(RequestCallback callback, String comment_id);_

_.replayMessage(RequestCallback callback, String message_id, String message) ;_