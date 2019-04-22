* command
`
ffmpeg -y -c:a aac_latm -i udp://@127.0.0.1:7788?fifo_size=500000 \
-map 0:v -c:v copy -bufsize 1024k -f hls -start_number 1 -hls_list_size 5 -hls_wrap 5 -hls_time 5 -hls_segment_filename /run/live/live3_video_%03d.ts -async 1 /run/live/live3_video.m3u8 \
-map 0:a -c:a aac -async 1 -f segment -segment_time 5 -segment_wrap 5 -segment_list_size 5 -segment_list_flags -live -segment_format aac -segment_list /run/live/live3_audio1.m3u8 /run/live/live3_audio1_%d.aac
`
* playlist
`
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=1200000,RESOLUTION=1920x1080,NAME="Main",CODECS="avc1.66.30",AUDIO="aac"
live3.m3u8
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="aac",LANGUAGE="en",NAME="LeftPart",DEFAULT=YES,AUTOSELECT=YES,URI="live3_audio1.m3u8"
`