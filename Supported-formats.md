# Supported container formats

The JAVE built-in ffmpeg executable gives support for the following multimedia container formats:
## Decoding
Formato	Descrizione
4xm	4X Technologies format
MTV	MTV format
RoQ	Id RoQ format
aac	ADTS AAC
ac3	raw ac3
aiff	Audio IFF
alaw	pcm A law format
amr	3gpp amr file format
apc	CRYO APC format
ape	Monkey's Audio
asf	asf format
au	SUN AU Format
avi	avi format
avs	AVISynth
bethsoftvid	Bethesda Softworks 'Daggerfall' VID format
c93	Interplay C93
daud	D-Cinema audio format
dsicin	Delphine Software International CIN format
dts	raw dts
dv	DV video format
dxa	dxa
ea	Electronic Arts Multimedia Format
ea_cdata	Electronic Arts cdata
ffm	ffm format
film_cpk	Sega FILM/CPK format
flac	raw flac
flic	FLI/FLC/FLX animation format
flv	flv format
gif	GIF Animation
gxf	GXF format
h261	raw h261
h263	raw h263
h264	raw H264 video format
idcin	Id CIN format
image2	image2 sequence
image2pipe	piped image2 sequence
ingenient	Ingenient MJPEG
ipmovie	Interplay MVE format
libnut	nut format
m4v	raw MPEG4 video format
matroska	Matroska File Format
mjpeg	MJPEG video
mm	American Laser Games MM format
mmf	mmf format
mov,mp4,m4a,3gp,3g2,mj2	QuickTime/MPEG4/Motion JPEG 2000 format
mp3	MPEG audio layer 3
mpc	musepack
mpc8	musepack8
mpeg	MPEG1 System format
mpegts	MPEG2 transport stream format
mpegtsraw	MPEG2 raw transport stream format
mpegvideo	MPEG video
mulaw	pcm mu law format
mxf	MXF format
nsv	NullSoft Video format
nut	nut format
nuv	NuppelVideo format
ogg	Ogg format
psxstr	Sony Playstation STR format
rawvideo	raw video format
redir	Redirector format
rm	rm format
rtsp	RTSP input format
s16be	pcm signed 16 bit big endian format
s16le	pcm signed 16 bit little endian format
s8	pcm signed 8 bit format
sdp	SDP
shn	raw shorten
siff	Beam Software SIFF
smk	Smacker Video
sol	Sierra SOL Format
swf	Flash format
thp	THP
tiertexseq	Tiertex Limited SEQ format
tta	true-audio
txd	txd format
u16be	pcm unsigned 16 bit big endian format
u16le	pcm unsigned 16 bit little endian format
u8	pcm unsigned 8 bit format
vc1	raw vc1
vmd	Sierra VMD format
voc	Creative Voice File format
wav	wav format
wc3movie	Wing Commander III movie format
wsaud	Westwood Studios audio format
wsvqa	Westwood Studios VQA format
wv	WavPack
yuv4mpegpipe	YUV4MPEG pipe format

## Encoding
Formato	Descrizione
3g2	3gp2 format
3gp	3gp format
RoQ	Id RoQ format
ac3	raw ac3
adts	ADTS AAC
aiff	Audio IFF
alaw	pcm A law format
amr	3gpp amr file format
asf	asf format
asf_stream	asf format
au	SUN AU Format
avi	avi format
crc	crc testing format
dv	DV video format
dvd	MPEG2 PS format (DVD VOB)
ffm	ffm format
flac	raw flac
flv	flv format
framecrc	framecrc testing format
gif	GIF Animation
gxf	GXF format
h261	raw h261
h263	raw h263
h264	raw H264 video format
image2	image2 sequence
image2pipe	piped image2 sequence
libnut	nut format
m4v	raw MPEG4 video format
matroska	Matroska File Format
mjpeg	MJPEG video
mmf	mmf format
mov	mov format
mp2	MPEG audio layer 2
mp3	MPEG audio layer 3
mp4	mp4 format
mpeg	MPEG1 System format
mpeg1video	MPEG video
mpeg2video	MPEG2 video
mpegts	MPEG2 transport stream format
mpjpeg	Mime multipart JPEG format
mulaw	pcm mu law format
null	null video format
nut	nut format
ogg	Ogg format
psp	psp mp4 format
rawvideo	raw video format
rm	rm format
rtp	RTP output format
s16be	pcm signed 16 bit big endian format
s16le	pcm signed 16 bit little endian format
s8	pcm signed 8 bit format
svcd	MPEG2 PS format (VOB)
swf	Flash format
u16be	pcm unsigned 16 bit big endian format
u16le	pcm unsigned 16 bit little endian format
u8	pcm unsigned 8 bit format
vcd	MPEG1 System format (VCD)
vob	MPEG2 PS format (VOB)
voc	Creative Voice File format
wav	wav format
yuv4mpegpipe	YUV4MPEG pipe format

# Built-in decoders and encoders

## The JAVE built-in ffmpeg executable contains the following decoders and encoders:
### Audio decoders
adpcm_4xm	adpcm_adx	adpcm_ct	adpcm_ea	adpcm_ea_r1
adpcm_ea_r2	adpcm_ea_r3	adpcm_ea_xas	adpcm_ima_amv	adpcm_ima_dk3
adpcm_ima_dk4	adpcm_ima_ea_eacs	adpcm_ima_ea_sead	adpcm_ima_qt	adpcm_ima_smjpeg
adpcm_ima_wav	adpcm_ima_ws	adpcm_ms	adpcm_sbpro_2	adpcm_sbpro_3
adpcm_sbpro_4	adpcm_swf	adpcm_thp	adpcm_xa	adpcm_yamaha
alac	ape	atrac 3	cook	dca
dsicinaudio	flac	g726	imc	interplay_dpcm
liba52	libamr_nb	libamr_wb	libfaad	libgsm
libgsm_ms	mace3	mace6	mp2	mp3
mp3adu	mp3on4	mpc sv7	mpc sv8	mpeg4aac
nellymoser	pcm_alaw	pcm_mulaw	pcm_s16be	pcm_s16le
pcm_s16le_planar	pcm_s24be	pcm_s24daud	pcm_s24le	pcm_s32be
pcm_s32le	pcm_s8	pcm_u16be	pcm_u16le	pcm_u24be
pcm_u24le	pcm_u32be	pcm_u32le	pcm_u8	pcm_zork
qdm2	real_144	real_288	roq_dpcm	shorten
smackaud	sol_dpcm	sonic	truespeech	tta
vmdaudio	vorbis	wavpack	wmav1	wmav2
ws_snd1	xan_dpcm	 	 	 

## Audio encoders
ac3	adpcm_adx	adpcm_ima_wav	adpcm_ms	adpcm_swf
adpcm_yamaha	flac	g726	libamr_nb	libamr_wb
libfaac	libgsm	libgsm_ms	libmp3lame	libvorbis
mp2	pcm_alaw	pcm_mulaw	pcm_s16be	pcm_s16le
pcm_s24be	pcm_s24daud	pcm_s24le	pcm_s32be	pcm_s32le
pcm_s8	pcm_u16be	pcm_u16le	pcm_u24be	pcm_u24le
pcm_u32be	pcm_u32le	pcm_u8	pcm_zork	roq_dpcm
sonic	sonicls	vorbis	wmav1	wmav2

## Video decoders
4xm	8bps	VMware video	aasc	amv
asv1	asv2	avs	bethsoftvid	bmp
c93	camstudio	camtasia	cavs	cinepak
cljr	cyuv	dnxhd	dsicinvideo	dvvideo
dxa	ffv1	ffvhuff	flashsv	flic
flv	fraps	gif	h261	h263
h263i	h264	huffyuv	idcinvideo	indeo2
indeo3	interplayvideo	jpegls	kmvc	loco
mdec	mjpeg	mjpegb	mmvideo	mpeg1video
mpeg2video	mpeg4	mpegvideo	msmpeg4	msmpeg4v1
msmpeg4v2	msrle	msvideo1	mszh	nuv
pam	pbm	pgm	pgmyuv	png
ppm	ptx	qdraw	qpeg	qtrle
rawvideo	roqvideo	rpza	rv10	rv20
sgi	smackvid	smc	snow	sp5x
svq1	svq3	targa	theora	thp
tiertexseqvideo	tiff	truemotion1	truemotion2	txd
ultimotion	vb	vc1	vcr1	vmdvideo
vp3	vp5	vp6	vp6a	vp6f
vqavideo	wmv1	wmv2	wmv3	wnv1
xan_wc3	xl	zlib	zmbv	 

## Video encoders
asv1	asv2	bmp	dnxhd	dvvideo
ffv1	ffvhuff	flashsv	flv	gif
h261	h263	h263p	huffyuv	jpegls
libtheora	libx264	libxvid	ljpeg	mjpeg
mpeg1video	mpeg2video	mpeg4	msmpeg4	msmpeg4v1
msmpeg4v2	pam	pbm	pgm	pgmyuv
png	ppm	qtrle	rawvideo	roqvideo
rv10	rv20	sgi	snow	svq1
targa	tiff	wmv1	wmv2	zlib
zmbv