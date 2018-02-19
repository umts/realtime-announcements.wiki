This setup verified on Ubuntu 16.04.

I needed to first do an aptitude update:

```
$ sudo apt update
```

First, some package dependencies:

```
$ sudo apt install git ruby-all-dev libssl-dev libreadline-dev zlib1g-dev espeak
```

## rbenv

The first step is to install `rbenv`, a Ruby version manager. First, clone the GH repo:

```
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
```

Then add `~/.rbenv/bin` to your PATH so that you can use the command line utility:

```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

Then having added rbenv, source it:

```
$ source ~/.bashrc
```

All being well, `type rbenv | head -n 1` should return `rbenv is a function`.

Then install `ruby-build` as an rbenv plugin using git:

```
$ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
```

## Dependency installation

Then pull the GH repo using HTTPS, and change into the project directory:

```
$ git clone https://github.com/umts/realtime-announcements.git ~/realtime-announcements
$ cd ~/realtime-announcements
```

Then setup a remote named `updates` which will communicate via HTTPS:

```
$ git remote add updates https://github.com/umts/realtime-announcements.git
```

Then install the Ruby version which is listed in the repository's `.ruby-version` file:

```
$ cat .ruby-version | xargs rbenv install
```

This will take some time.

Then tell rbenv that you want to use that version locally (in this project):

```
$ cat .ruby-version | xargs rbenv local
```

Next, you'll need the ruby executable `bundler` in order to install the Ruby dependencies.

```
$ gem install bundler
```

Then run bundler to install Ruby dependencies:

```
$ bundle
```

## Customization

1. Create a `stop_ids.txt` file similar to the `stop_ids.txt.example` file that comes with the repository. This should list the Avail/Hastus IDs of the stops you wish to monitor.
2. Create a `audio_command.txt` file with the single line `aplay`:
    ```
    $ echo "aplay" >> audio_command.txt
    ```
3. Create a `speech_command.txt` file with the single line `espeak`:
    ```
    $ echo "espeak" >> speech_command.txt
    ```
4. Place the shared `github_token.txt` file in the project directory.

## Testing

Test using:

```
$ bundle exec rake announcer:announce_all
```

This will announce all departures, regardless of how far in advance.

## Deployment

Once the system is in place, set it to run every minute with:

```
$ bundle exec whenever -w
```

run in the project directory.

You can suspend running with:

```
$ bundle exec whenever -c
```

This will also prevent future updates to the code from taking effect.