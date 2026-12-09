# Voice & Audio Models Reference

Complete parameter reference for all voice and audio models. All models use version `0.0.1`.

# Text To Voice

---

## Mureka | Create Podcast

**Slug:** `mureka-create-podcast`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `conversations` | array | No | — | — | Speaker limit: This model supports exactly 2 speakers (two Voice IDs). Requests with more than two speakers are not s... |

---

## Mureka | Stem Song

**Slug:** `mureka-stem-song`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `url` | string | Yes | — | — | — |

---

## Minimax Music v2

**Slug:** `minimax-music-v2`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `audio_setting` | object | No | — | — | — |
| `prompt` | string | Yes | — | — | A description of the music, specifying style, mood, and scenario. 10-300 characters. |
| `lyrics_prompt` | string | Yes | — | — | Lyrics of the song. Use n to separate lines. You may add structure tags like [Intro], [Verse], [Chorus], [Bridge], [O... |

---

## Kling V1 | Text to Speech

**Slug:** `kling-v1-tts`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `text` | string | Yes | — | — | The text to be converted to speech Max 120 character |
| `voice_id` | string | No | `"genshin_vindi2"` | genshin_vindi2,zhinen_xuesheng,AOT,ai_shatang,genshin_klee2,genshin_kirara,ai... | The voice ID to use for speech synthesis |
| `voice_speed` | number | No | `"1"` | — | Rate of speech |

---

## Minimax Music | V1.5

**Slug:** `minimax-music-v1-5`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `prompt` | string | Yes | — | — | Lyrics, supports [intro][verse][chorus][bridge][outro] sections. 10-600 characters. |
| `lyrics_prompt` | string | Yes | — | — | Control music generation. 10-3000 characters. |

---

## Stable Audio 2.5 | Text to Audio

**Slug:** `stable-audio-2-5-text-to-audio`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `prompt` | string | Yes | — | — | The prompt to generate audio from |
| `seconds_total` | integer | No | `"190"` | — | The duration of the audio clip to generate |
| `num_inference_steps` | integer | No | `"8"` | — | The number of steps to denoise the audio for |
| `guidance_scale` | integer | No | `"1"` | — | How strictly the diffusion process adheres to the prompt text (higher values make your audio closer to your prompt). |
| `seed` | integer | No | — | — | — |

---

## Kokoro 82M

**Slug:** `kokoro-82m`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `voice` | string | No | `"af"` | af,af_bella,af_sarah,am_adam,am_michael,bf_emma,bf_isabella,bm_george,bm_lewi... | An enumeration. |
| `speed` | number | No | `"1"` | — | Speech speed multiplier (0.5 = half speed, 2.0 = double speed) |
| `text` | string | Yes | — | — | Text input (long text is automatically split into smaller chunks) |

---

# Voice To Text

---

## Wizper with Timestamp

**Slug:** `wizper-with-timestamp`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `audio_url` | string | Yes | — | — | URL of the audio file to transcribe. Supported formats: mp3, mp4, mpeg, mpga, m4a, wav or webm. |
| `task` | string | No | `"transcribe"` | transcribe, translate | Task to perform on the audio file. Either transcribe or translate. |
| `language` | string | No | — | af,am,ar,as,az,ba,be,bg,bn,bo,br,bs,ca,cs,cy,da,de,el,en,es,et,eu,fa,fi,fo,fr... | Language of the audio file. If translate is selected as the task, the audio will be translated to English, regardless... |
| `chunk_level` | string | No | `"segment"` | — | Level of the chunks to return. |
| `max_segment_len` | integer | No | `"29"` | — | Maximum speech segment duration in seconds before splitting. |
| `merge_chunks` | boolean | No | `"True"` | — | Whether to merge consecutive chunks. When enabled, chunks are merged if their combined duration does not exceed max_s... |
| `version` | string | No | `"3"` | — | Version of the model to use. All of the models are the Whisper large variant. |

---

## Whisper Diarization

**Slug:** `whisper-diarization`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `file_string` | string | No | — | — | Either provide: Base64 encoded audio file, |
| `file_url` | string | No | — | — | Or provide: A direct audio file URL |
| `file` | string | Yes | — | — | Or an audio file |
| `group_segments` | boolean | No | `"True"` | — | Group segments of same speaker shorter apart than 2 seconds |
| `num_speakers` | integer | No | `"2"` | — | Number of speakers, leave empty to autodetect. |
| `translate` | boolean | No | `"false"` | — | Translate the speech into English. |
| `language` | string | No | `"en"` | — | Language of the spoken words as a language code like 'en'. Leave empty to auto detect language. |
| `prompt` | string | No | — | — | Vocabulary: provide names, acronyms and loanwords in a list. Use punctuation for best accuracy. |

---

## Whisper

**Slug:** `whisper`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `audio_url` | string | Yes | — | — | URL of the audio file to transcribe. Supported formats: mp3, mp4, mpeg, mpga, m4a, wav or webm. |
| `task` | string | No | `"transcribe"` | transcribe,translate | Task to perform on the audio file. Either transcribe or translate. |
| `language` | string | No | — | af,am,ar,as,az,ba,be,bg,bn,bo,br,bs,ca,cs,cy,da,de,el,en,es,et,eu,fa,fi,fo,fr... | Language of the audio file. If set to null, the language will be automatically detected. Defaults to null. If transla... |
| `diarize` | boolean | No | `"False"` | — | Whether to diarize the audio file. Defaults to false. Setting to true will add costs proportional to diarization infe... |
| `chunk_level` | string | No | `"segment"` | none,segment,word | Level of the chunks to return. Either none, segment or word. `none` would imply that all of the audio will be transcr... |
| `version` | string | No | `"3"` | 3 | Version of the model to use. All of the models are the Whisper large variant. |
| `batch_size` | integer | No | `"64"` | — | — |
| `prompt` | string | No | — | — | Prompt to use for generation. Defaults to an empty string. |
| `num_speakers` | integer | No | — | — | Number of speakers in the audio file. Defaults to null. If not provided, the number of speakers will be automatically... |

---

## Wizper

**Slug:** `wizper`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `audio_url` | string | Yes | — | — | URL of the audio file to transcribe. Supported formats: mp3, mp4, mpeg, mpga, m4a, wav or webm. |
| `task` | string | No | `"transcribe"` | transcribe,translate | Task to perform on the audio file. Either transcribe or translate. |
| `language` | string | No | — | af,am,ar,as,az,ba,be,bg,bn,bo,br,bs,ca,cs,cy,da,de,el,en,es,et,eu,fa,fi,fo,fr... | Language of the audio file. If translate is selected as the task, the audio will be translated to English, regardless... |
| `chunk_level` | string | No | `"segment"` | — | Level of the chunks to return. |
| `version` | string | No | `"3"` | — | Version of the model to use. All of the models are the Whisper large variant. |

---

## Incredibly Fast Whisper

**Slug:** `incredibly-fast-whisper`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `audio` | string | Yes | `"https://storage.googleapis.com/magicpoint/inputs/fast-whisper-input.wav"` | — | Audio refers to the sound or recording that is being analyzed or processed. |
| `task` | string | No | `"transcribe"` | transcribe | Task defines the specific operation or activity the model is required to perform on the input audio. |
| `language` | string | No | `"None"` | None,afrikaans,amharic,arabic,azerbaijani,belarusian,bosnian,breton,bulgarian... | Language refers to the specific language in which the input audio is provided. |
| `batch_size` | integer | No | `"24"` | — | Batch size is the number of samples processed together in one iteration. |
| `timestamp` | string | No | `"chunk"` | chunk,word | Timestamp denotes the specific time at which an event occurs in the audio. |
| `diarise_audio` | boolean | No | — | — | Diarise audio involves splitting a conversation into segments based on who is speaking. |
| `hf_token` | string | No | — | — | HF token is a special key used to authenticate and access resources on the Hugging Face platform. |

---

# Voice To Voice

---

## Mureka | Extend Song

**Slug:** `mureka-extend-song`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `lyrics` | string | Yes | — | — | The lyrics to be extended. |
| `extend_at` | integer | Yes | — | — | Extending start time (milliseconds). If greater than song duration, defaults to song duration. Valid range: [8000,420... |
| `upload_audio_id` | string | No | — | — | Upload ID of the song to be extended, generated by the files/upload API (purpose: audio). Only supports songs generat... |
| `song_id` | string | No | — | — | Song ID for extending, generated by the song/generate API. Mutually exclusive with the upload_audio_id parameter. |

---

## Rvc v2

**Slug:** `rvc-v2`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `input_audio` | string | Yes | — | — | Upload your audio file here. |
| `rvc_model` | string | No | `"CUSTOM"` | Obama,Trump,Sandy,Rogan,CUSTOM | An enumeration. |
| `custom_rvc_model_download_url` | string | No | — | — | Identifier for a custom RVC model. Only use with user-provided, trusted model references. |
| `pitch_change` | number | No | `"0"` | — | Adjust pitch of AI vocals in semitones. Use positive values to increase pitch, negative to decrease. |
| `index_rate` | number | No | `"0.5"` | — | Control how much of the AI's accent to leave in the vocals. |
| `filter_radius` | integer | No | `"3"` | — | If >=3: apply median filtering to the harvested pitch results. |
| `rms_mix_rate` | number | No | `"0.25"` | — | Control how much to use the original vocal's loudness (0) or a fixed loudness (1). |
| `f0_method` | string | No | `"rmvpe"` | rmvpe,mangio-crepe | An enumeration. |
| `crepe_hop_length` | integer | No | `"128"` | — | When `f0_method` is set to `mangio-crepe`, this controls how often it checks for pitch changes in milliseconds. |
| `protect` | number | No | `"0.33"` | — | Control how much of the original vocals' breath and voiceless consonants to leave in the AI vocals. Set 0.5 to disable. |
| `output_format` | string | No | `"wav"` | mp3,wav | An enumeration. |

---

## XTTS

**Slug:** `xtts-v2`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `text` | string | No | `"Hello, you are now at Eachlabs AI. If you need any support, just contact us."` | — | This is the written input that you want to be converted into spoken words. |
| `speaker` | string | Yes | — | — | This determines the specific voice or persona that will speak the provided text. |
| `language` | string | No | `"en"` | en,es,fr,de,it,pt,pl,tr,ru,nl,cs,ar,zh,hu,ko,hi | This refers to the choice of language for the text-to-speech synthesis. |
| `cleanup_voice` | boolean | No | `"true"` | — | This option helps in refining and improving the quality of the generated speech. |

---

## Voice Changer

**Slug:** `realistic-voice-cloning`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `song_input` | string | Yes | — | — | The original song file provided as input. |
| `rvc_model` | string | No | `"Squidward"` | Squidward,MrKrabs,Plankton,Drake,Vader,Trump,Biden,Obama,Guitar,Voilin,CUSTOM | The specific RVC model used for the function. |
| `custom_rvc_model_download_url` | string | No | — | — | Identifier for a custom RVC model. Only use with user-provided, trusted model references. |
| `pitch_change` | string | No | `"no-change"` | no-change,male-to-female,female-to-male | Alteration in the pitch of the audio. |
| `index_rate` | number | No | `"0.5"` | — | The frequency at which indexing is performed. |
| `filter_radius` | integer | No | `"3"` | — | Range of frequencies affected by the filter. |
| `rms_mix_rate` | number | No | `"0.25"` | — | Ratio of root mean square levels for mixing. |
| `pitch_detection_algorithm` | string | No | `"rmvpe"` | rmvpe,mangio-crepe | The method used to detect the pitch of the vocals and instruments. |
| `crepe_hop_length` | integer | No | `"128"` | — | The step size for the pitch detection process using the CREPE algorithm. |
| `protect` | number | No | `"0.33"` | — | Safety or backup mechanism for the original audio. |
| `main_vocals_volume_change` | number | No | `"0"` | — | Adjustment of the main vocals' volume. |
| `backup_vocals_volume_change` | number | No | `"0"` | — | Adjustment of the backup vocals' volume. |
| `instrumental_volume_change` | number | No | `"0"` | — | Change in the volume of the instrumental part of the song. |
| `pitch_change_all` | number | No | `"0"` | — | Modification of the pitch for all elements of the song. |
| `reverb_size` | number | No | `"0.15"` | — | The perceived size of the reverb effect location. |
| `reverb_wetness` | number | No | `"0.2"` | — | The amount of the reverb effect applied (wet signal). |
| `reverb_dryness` | number | No | `"0.8"` | — | The degree to which the direct sound is present without reverb (dry signal). |
| `reverb_damping` | number | No | `"0.7"` | — | The reduction of high frequencies in the reverb effect. |
| `output_format` | string | No | `"mp3"` | mp3,wav | The format of the resulting audio file. |

---

## Toolkit - Video Convert

**Slug:** `toolkit`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `task` | string | Yes | — | convert_input_to_mp4,convert_input_to_gif,extract_video_audio_as_mp3,zipped_f... | An enumeration. |
| `input_file` | string | Yes | — | — | File – zip, image or video to process |
| `fps` | integer | No | `"1"` | — | frames per second, if relevant. Use 0 to keep original fps (or use default). Converting to GIF defaults to 12fps |

---

## Ffmpeg Api | Merge Audio Video

**Slug:** `ffmpeg-api-merge-audio-video`

| Parameter | Type | Required | Default | Options / Constraints | Description |
|-----------|------|----------|---------|----------------------|-------------|
| `video_url` | string | Yes | — | — | URL of the video file to use as the video track |
| `audio_url` | string | Yes | — | — | URL of the audio file to use as the audio track |
| `start_offset` | number | No | `"0"` | — | Offset in seconds for when the audio should start relative to the video |

---
