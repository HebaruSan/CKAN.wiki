## Dependencies

### Mono

Install [`mono-complete`](https://software.opensuse.org/package/mono-complete):

```sh
sudo zypper in mono-complete
```

## Run CKAN

Launch CKAN with mono:

```sh
mono ckan.exe
```

## Troubleshooting

### Certificates

See [[SSL certificate errors]] if you encounter errors related to certificates.

### Label wrapping glitches

If you see missing text in various places in CKAN:

![wrapped-labels](https://user-images.githubusercontent.com/1559108/57491348-19762980-7282-11e9-9a01-9930d8b2ebfd.png)

Then either turn off font hinting or change the style to hintfull. This can be done in the Fontweak tool:

![fontconfig-screenshot](https://user-images.githubusercontent.com/1559108/59162618-9b43b780-8ab9-11e9-8bec-44c7baee17a7.png)